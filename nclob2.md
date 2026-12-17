# OCI: UDT 中 CLOB / NCLOB 绑定读写 ("中国")

## 编译与运行

```bash
# Linux, Instant Client (basic + sdk 包)
export OCI_HOME=/opt/oracle/instantclient_19_x
make OCI_HOME=$OCI_HOME
./oci_udt_lob scott tiger //127.0.0.1:1521/orclpdb1
```

需要账号有 `CREATE TYPE`、`CREATE TABLE` 权限。程序会 DROP 并重建 `t_doc` 和 `tab_doc`。

## 程序做了什么

1. 查询数据库字符集和国家字符集。
2. 创建 `t_doc(id NUMBER, c_text CLOB, n_text NCLOB)` 和表 `tab_doc(d t_doc)`。
3. 创建两个临时 LOB，CLOB 用 `SQLCS_IMPLICIT`，NCLOB 用 `SQLCS_NCHAR`，写入 UTF-8 的 "中国"。
4. 以绑定变量执行 `INSERT INTO tab_doc VALUES (t_doc(:1,:2,:3))`。绑定 NCLOB 时必须设置 `OCI_ATTR_CHARSET_FORM = SQLCS_NCHAR`。
5. 查询读回，分别以 UTF-8 和 UTF-16 读出 CLOB / NCLOB，打印字符数、字节数、十六进制。
6. 同时用 SQL 的 `DBMS_LOB.GETLENGTH` 和 `LENGTHB` 在服务端验证。

## 预期输出（数据库字符集 AL32UTF8，国家字符集 AL16UTF16）

```
  [CLOB ] OCILobGetLength2 (chars) = 2
      read as UTF-8 : bytes=6 chars=2  hex=E4 B8 AD E5 9B BD  text="中国"
      read as UTF-16: bytes=4 chars=2  hex=...
  [NCLOB] OCILobGetLength2 (chars) = 2
      read as UTF-8 : bytes=6 chars=2  hex=E4 B8 AD E5 9B BD  text="中国"
      read as UTF-16: bytes=4 chars=2  hex=...
  DBMS_LOB.GETLENGTH: CLOB=2 NCLOB=2 (chars)
  LENGTHB           : CLOB=6 (db charset bytes)  NCLOB=4 (nchar charset bytes)
```

要点：

- 内容一致，字符长度都是 2。
- 服务端存储字节数不同（CLOB 按数据库字符集，NCLOB 按国家字符集），客户端读出的字节数只取决于你指定的 `csid`。
- 若数据库字符集不支持中文（如 WE8MSWIN1252），CLOB 会显示为 `¿¿`，NCLOB 仍然正确。这种情况可用该程序直接复现。

## 备注

- 这里用 SQL 构造函数 `t_doc(:1,:2,:3)` 配合 LOB 绑定变量来写 UDT，避免了 OCI 对象缓存 API（`OCIObjectNew`、`OCITypeByName`、`OCIBindObject`）。两种方式写入 LOB 的字符集规则相同。
- JDBC 中对应的写法是 `setClob` 与 `setNClob`（或 `setNString`）；ODP.NET 中是 `OracleDbType.Clob` 与 `OracleDbType.NClob`。

## 对象 API 版本 (oci_udt_obj.c)

`oci_udt_lob.c` 用 SQL 构造函数绕开了对象 API。`oci_udt_obj.c` 使用真正的 UDT 绑定流程:

| 步骤 | 函数 |
|---|---|
| 环境带对象缓存 | `OCIEnvNlsCreate(..., OCI_OBJECT, ...)` |
| 取类型描述符 | `OCITypeByName` |
| 创建对象实例 | `OCIObjectNew` + `OCIObjectGetInd` |
| 绑定写入 | `OCIBindByName(SQLT_NTY)` + `OCIBindObject` |
| 读取 | `OCIDefineByPos(SQLT_NTY)` + `OCIDefineObject` |
| 释放 | `OCIObjectFree` |

```bash
make OCI_HOME=/opt/oracle/instantclient_19_x
./oci_udt_obj scott tiger //127.0.0.1:1521/orclpdb1
```

注意: LOB 属性的赋值方式 (把临时 LOB 定位符指针直接放进对象结构, 同时把 null 指示器置为 NOTNULL) 未在真实数据库上验证过。如果 INSERT 时报 ORA-22275 / ORA-22922 之类的 LOB 错误, 请把完整报错发给我。


/*
 * oci_udt_obj.c  -- 对象 API 版本
 *
 * 使用: OCITypeByName / OCIObjectNew / OCIObjectGetInd /
 *       OCIBindObject / OCIDefineObject
 * 对 UDT t_doc(id NUMBER, c_text CLOB, n_text NCLOB) 整体绑定写入和读取,
 * 值都是 "中国", 然后对比 CLOB / NCLOB 的内容与长度。
 *
 * 运行: ./oci_udt_obj <user> <password> <connect_string>
 */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>
#include <oci.h>

/* "中国" 的 UTF-8 编码 */
static const char TEXT_UTF8[] = "\xE4\xB8\xAD\xE5\x9B\xBD";
#define TEXT_UTF8_LEN 6

/* 与 CREATE TYPE t_doc 对应的 C 结构 (等价于 OTT 生成的内容) */
typedef struct t_doc {
    OCINumber      id;
    OCILobLocator *c_text;   /* CLOB  */
    OCILobLocator *n_text;   /* NCLOB */
} t_doc;

typedef struct t_doc_ind {
    OCIInd _atomic;
    OCIInd id;
    OCIInd c_text;
    OCIInd n_text;
} t_doc_ind;

static OCIEnv    *envhp = NULL;
static OCIError  *errhp = NULL;
static OCISvcCtx *svchp = NULL;

static void check(sword rc, const char *what)
{
    if (rc == OCI_SUCCESS || rc == OCI_SUCCESS_WITH_INFO)
        return;
    OraText msg[1024] = {0};
    sb4 code = 0;
    if (rc == OCI_ERROR && errhp)
        OCIErrorGet(errhp, 1, NULL, &code, msg, sizeof(msg), OCI_HTYPE_ERROR);
    fprintf(stderr, "[OCI ERROR] %s: rc=%d code=%d %s\n", what, rc, (int)code, (char *)msg);
    exit(1);
}

static void exec_sql(const char *sql, int ignore_err)
{
    OCIStmt *stmt = NULL;
    check(OCIHandleAlloc(envhp, (void **)&stmt, OCI_HTYPE_STMT, 0, NULL), "alloc stmt");
    sword rc = OCIStmtPrepare(stmt, errhp, (const OraText *)sql, (ub4)strlen(sql),
                              OCI_NTV_SYNTAX, OCI_DEFAULT);
    if (rc == OCI_SUCCESS)
        rc = OCIStmtExecute(svchp, stmt, errhp, 1, 0, NULL, NULL, OCI_DEFAULT);
    if (!ignore_err)
        check(rc, sql);
    OCIHandleFree(stmt, OCI_HTYPE_STMT);
}

static void hexdump(const unsigned char *p, size_t n)
{
    for (size_t i = 0; i < n; i++)
        printf("%02X ", p[i]);
}

static void setup_schema(void)
{
    exec_sql("DROP TABLE tab_doc", 1);
    exec_sql("DROP TYPE t_doc FORCE", 1);
    exec_sql("CREATE TYPE t_doc AS OBJECT ("
             " id NUMBER, c_text CLOB, n_text NCLOB)", 0);
    exec_sql("CREATE TABLE tab_doc (d t_doc)", 0);
    printf("schema ready: TYPE t_doc, TABLE tab_doc\n");
}

/* 创建临时 LOB 并写入 "中国"; csfrm 区分 CLOB / NCLOB */
static OCILobLocator *make_temp_lob(ub1 csfrm)
{
    OCILobLocator *loc = NULL;
    check(OCIDescriptorAlloc(envhp, (void **)&loc, OCI_DTYPE_LOB, 0, NULL), "alloc lob");
    check(OCILobCreateTemporary(svchp, errhp, loc, OCI_DEFAULT, csfrm,
                                OCI_TEMP_CLOB, FALSE, OCI_DURATION_SESSION),
          "create temp lob");
    oraub8 byte_amt = TEXT_UTF8_LEN, char_amt = 0;
    check(OCILobWrite2(svchp, errhp, loc, &byte_amt, &char_amt, 1,
                       (void *)TEXT_UTF8, TEXT_UTF8_LEN, OCI_ONE_PIECE,
                       NULL, NULL, OCI_UTF8ID, csfrm), "lob write");
    printf("  write %s: byte_amt=%llu char_amt=%llu\n",
           csfrm == SQLCS_NCHAR ? "NCLOB" : "CLOB ",
           (unsigned long long)byte_amt, (unsigned long long)char_amt);
    return loc;
}

/* ---------------- 写入: 对象绑定 ---------------- */
static void insert_object(OCIType *tdo, int id)
{
    t_doc     *obj = NULL;
    t_doc_ind *ind = NULL;
    OCIStmt   *stmt = NULL;
    OCIBind   *bnd = NULL;
    const char *sql = "INSERT INTO tab_doc VALUES (:obj)";

    printf("== INSERT (OCIBindObject) ==\n");

    /* 1. 在对象缓存中创建 transient 对象实例 */
    check(OCIObjectNew(envhp, errhp, svchp, OCI_TYPECODE_OBJECT, tdo, NULL,
                       OCI_DURATION_SESSION, TRUE, (void **)&obj), "OCIObjectNew");
    check(OCIObjectGetInd(envhp, errhp, obj, (void **)&ind), "OCIObjectGetInd");

    /* 2. 设置属性及 null 指示器 */
    ind->_atomic = OCI_IND_NOTNULL;

    check(OCINumberFromInt(errhp, &id, sizeof(id), OCI_NUMBER_SIGNED, &obj->id),
          "number from int");
    ind->id = OCI_IND_NOTNULL;

    obj->c_text = make_temp_lob(SQLCS_IMPLICIT);   /* CLOB  */
    ind->c_text = OCI_IND_NOTNULL;
    obj->n_text = make_temp_lob(SQLCS_NCHAR);      /* NCLOB */
    ind->n_text = OCI_IND_NOTNULL;

    /* 3. 绑定对象 */
    check(OCIHandleAlloc(envhp, (void **)&stmt, OCI_HTYPE_STMT, 0, NULL), "alloc stmt");
    check(OCIStmtPrepare(stmt, errhp, (const OraText *)sql, (ub4)strlen(sql),
                         OCI_NTV_SYNTAX, OCI_DEFAULT), "prepare insert");
    check(OCIBindByName(stmt, &bnd, errhp, (const OraText *)":obj", -1,
                        NULL, 0, SQLT_NTY, NULL, NULL, NULL, 0, NULL, OCI_DEFAULT),
          "bind by name");
    check(OCIBindObject(bnd, errhp, tdo, (void **)&obj, NULL, (void **)&ind, NULL),
          "OCIBindObject");

    check(OCIStmtExecute(svchp, stmt, errhp, 1, 0, NULL, NULL, OCI_COMMIT_ON_SUCCESS),
          "execute insert");
    printf("  inserted & committed\n");

    /* 4. 清理: 先释放 LOB, 再把指针置空, 最后释放对象 */
    OCILobFreeTemporary(svchp, errhp, obj->c_text);
    OCILobFreeTemporary(svchp, errhp, obj->n_text);
    OCIDescriptorFree(obj->c_text, OCI_DTYPE_LOB);
    OCIDescriptorFree(obj->n_text, OCI_DTYPE_LOB);
    obj->c_text = NULL;  ind->c_text = OCI_IND_NULL;
    obj->n_text = NULL;  ind->n_text = OCI_IND_NULL;
    OCIObjectFree(envhp, errhp, obj, OCI_DEFAULT);
    OCIHandleFree(stmt, OCI_HTYPE_STMT);
}

/* ---------------- 读取 LOB 并显示 ---------------- */
static void dump_lob(const char *label, OCILobLocator *loc, ub1 csfrm)
{
    oraub8 len_chars = 0;
    check(OCILobGetLength2(svchp, errhp, loc, &len_chars), "lob length");
    printf("  [%s] OCILobGetLength2 (chars) = %llu\n", label, (unsigned long long)len_chars);

    struct { const char *name; ub2 csid; } enc[] = {
        { "UTF-8 ", OCI_UTF8ID  },
        { "UTF-16", OCI_UTF16ID },
    };
    for (int i = 0; i < 2; i++) {
        unsigned char buf[1024];
        oraub8 byte_amt = 0, char_amt = len_chars;
        memset(buf, 0, sizeof(buf));
        check(OCILobRead2(svchp, errhp, loc, &byte_amt, &char_amt, 1,
                          buf, sizeof(buf), OCI_ONE_PIECE, NULL, NULL,
                          enc[i].csid, csfrm), "lob read");
        printf("      read as %s: bytes=%llu chars=%llu  hex=",
               enc[i].name, (unsigned long long)byte_amt, (unsigned long long)char_amt);
        hexdump(buf, (size_t)byte_amt);
        if (enc[i].csid == OCI_UTF8ID)
            printf(" text=\"%.*s\"", (int)byte_amt, (char *)buf);
        printf("\n");
    }
}

/* ---------------- 读取: OCIDefineObject ---------------- */
static void select_object(OCIType *tdo, int id)
{
    OCIStmt   *stmt = NULL;
    OCIDefine *def = NULL;
    OCIBind   *b1 = NULL;
    t_doc     *obj = NULL;      /* 由 OCI 在对象缓存中分配 */
    t_doc_ind *ind = NULL;
    const char *sql = "SELECT t.d FROM tab_doc t WHERE t.d.id = :1";

    printf("== SELECT (OCIDefineObject) ==\n");
    check(OCIHandleAlloc(envhp, (void **)&stmt, OCI_HTYPE_STMT, 0, NULL), "alloc stmt");
    check(OCIStmtPrepare(stmt, errhp, (const OraText *)sql, (ub4)strlen(sql),
                         OCI_NTV_SYNTAX, OCI_DEFAULT), "prepare select");
    check(OCIBindByPos(stmt, &b1, errhp, 1, &id, sizeof(id), SQLT_INT,
                       NULL, NULL, NULL, 0, NULL, OCI_DEFAULT), "bind id");

    check(OCIDefineByPos(stmt, &def, errhp, 1, NULL, 0, SQLT_NTY,
                         NULL, NULL, NULL, OCI_DEFAULT), "define by pos");
    check(OCIDefineObject(def, errhp, tdo, (void **)&obj, NULL, (void **)&ind, NULL),
          "OCIDefineObject");

    check(OCIStmtExecute(svchp, stmt, errhp, 0, 0, NULL, NULL, OCI_DEFAULT), "execute select");
    sword rc = OCIStmtFetch2(stmt, errhp, 1, OCI_FETCH_NEXT, 0, OCI_DEFAULT);
    if (rc == OCI_NO_DATA) {
        printf("  no row found\n");
    } else {
        check(rc, "fetch");
        sb4 rid = 0;
        check(OCINumberToInt(errhp, &obj->id, sizeof(rid), OCI_NUMBER_SIGNED, &rid),
              "number to int");
        printf("  id=%d  (indicators: obj=%d c_text=%d n_text=%d)\n", (int)rid,
               (int)ind->_atomic, (int)ind->c_text, (int)ind->n_text);
        dump_lob("CLOB ", obj->c_text, SQLCS_IMPLICIT);
        dump_lob("NCLOB", obj->n_text, SQLCS_NCHAR);
    }
    OCIHandleFree(stmt, OCI_HTYPE_STMT);
}

/* ---------------- 服务端验证长度 ---------------- */
static void server_side_check(int id)
{
    OCIStmt *stmt = NULL;
    OCIBind *b1 = NULL;
    OCIDefine *d[4] = {0};
    sb4 v[4] = {0};
    const char *sql =
        "SELECT DBMS_LOB.GETLENGTH(t.d.c_text), DBMS_LOB.GETLENGTH(t.d.n_text),"
        "       LENGTHB(TO_CHAR(t.d.c_text)), LENGTHB(TO_NCHAR(t.d.n_text)) "
        "FROM tab_doc t WHERE t.d.id = :1";

    check(OCIHandleAlloc(envhp, (void **)&stmt, OCI_HTYPE_STMT, 0, NULL), "alloc stmt");
    check(OCIStmtPrepare(stmt, errhp, (const OraText *)sql, (ub4)strlen(sql),
                         OCI_NTV_SYNTAX, OCI_DEFAULT), "prepare verify");
    check(OCIBindByPos(stmt, &b1, errhp, 1, &id, sizeof(id), SQLT_INT,
                       NULL, NULL, NULL, 0, NULL, OCI_DEFAULT), "bind id");
    for (int i = 0; i < 4; i++)
        check(OCIDefineByPos(stmt, &d[i], errhp, i + 1, &v[i], sizeof(sb4), SQLT_INT,
                             NULL, NULL, NULL, OCI_DEFAULT), "define");
    check(OCIStmtExecute(svchp, stmt, errhp, 0, 0, NULL, NULL, OCI_DEFAULT), "execute verify");
    check(OCIStmtFetch2(stmt, errhp, 1, OCI_FETCH_NEXT, 0, OCI_DEFAULT), "fetch verify");
    printf("== server side ==\n");
    printf("  DBMS_LOB.GETLENGTH: CLOB=%d NCLOB=%d (chars)\n", (int)v[0], (int)v[1]);
    printf("  LENGTHB           : CLOB=%d (db charset)  NCLOB=%d (nchar charset)\n",
           (int)v[2], (int)v[3]);
    OCIHandleFree(stmt, OCI_HTYPE_STMT);
}

static void show_charsets(void)
{
    OCIStmt *stmt = NULL;
    OCIDefine *d1 = NULL, *d2 = NULL;
    char name[64], value[64];
    const char *sql =
        "SELECT parameter, value FROM nls_database_parameters "
        "WHERE parameter IN ('NLS_CHARACTERSET','NLS_NCHAR_CHARACTERSET')";
    printf("== database charsets ==\n");
    check(OCIHandleAlloc(envhp, (void **)&stmt, OCI_HTYPE_STMT, 0, NULL), "alloc stmt");
    check(OCIStmtPrepare(stmt, errhp, (const OraText *)sql, (ub4)strlen(sql),
                         OCI_NTV_SYNTAX, OCI_DEFAULT), "prepare charset");
    check(OCIDefineByPos(stmt, &d1, errhp, 1, name,  sizeof(name),  SQLT_STR, NULL, NULL, NULL, OCI_DEFAULT), "def1");
    check(OCIDefineByPos(stmt, &d2, errhp, 2, value, sizeof(value), SQLT_STR, NULL, NULL, NULL, OCI_DEFAULT), "def2");
    check(OCIStmtExecute(svchp, stmt, errhp, 0, 0, NULL, NULL, OCI_DEFAULT), "exec charset");
    while (OCIStmtFetch2(stmt, errhp, 1, OCI_FETCH_NEXT, 0, OCI_DEFAULT) == OCI_SUCCESS)
        printf("  %s = %s\n", name, value);
    OCIHandleFree(stmt, OCI_HTYPE_STMT);
}

int main(int argc, char **argv)
{
    if (argc < 4) {
        fprintf(stderr, "usage: %s <user> <password> <connect_string>\n", argv[0]);
        return 2;
    }
    const char *user = argv[1], *pass = argv[2], *db = argv[3];

    /* 必须带 OCI_OBJECT 才能使用对象缓存 / OCITypeByName */
    check(OCIEnvNlsCreate(&envhp, OCI_OBJECT, NULL, NULL, NULL, NULL, 0, NULL,
                          OCI_UTF8ID, OCI_UTF8ID), "env create");
    check(OCIHandleAlloc(envhp, (void **)&errhp, OCI_HTYPE_ERROR, 0, NULL), "alloc err");
    check(OCILogon2(envhp, errhp, &svchp,
                    (const OraText *)user, (ub4)strlen(user),
                    (const OraText *)pass, (ub4)strlen(pass),
                    (const OraText *)db,   (ub4)strlen(db),
                    OCI_DEFAULT), "logon");
    printf("connected.\n");

    show_charsets();
    setup_schema();

    /* 取得类型描述符 (TDO): 必须在类型创建之后 */
    char schema[128];
    size_t i;
    for (i = 0; user[i] && i < sizeof(schema) - 1; i++)
        schema[i] = (char)toupper((unsigned char)user[i]);
    schema[i] = '\0';
    const char *tname = "T_DOC";
    OCIType *tdo = NULL;
    check(OCITypeByName(envhp, errhp, svchp,
                        (const text *)schema, (ub4)strlen(schema),
                        (const text *)tname,  (ub4)strlen(tname),
                        NULL, 0, OCI_DURATION_SESSION, OCI_TYPEGET_ALL, &tdo),
          "OCITypeByName");

    insert_object(tdo, 1);
    select_object(tdo, 1);
    server_side_check(1);

    OCILogoff(svchp, errhp);
    OCIHandleFree(errhp, OCI_HTYPE_ERROR);
    OCIHandleFree(envhp, OCI_HTYPE_ENV);
    return 0;
}



--
# 用法:
#   Instant Client SDK:  make OCI_HOME=/opt/oracle/instantclient_19_x
#   完整客户端/服务器:   make OCI_HOME=$ORACLE_HOME

OCI_HOME ?= $(ORACLE_HOME)

CC      = gcc
CFLAGS  = -O2 -Wall -I$(OCI_HOME)/sdk/include -I$(OCI_HOME)/rdbms/public
LDFLAGS = -L$(OCI_HOME) -L$(OCI_HOME)/lib -lclntsh -Wl,-rpath,$(OCI_HOME) -Wl,-rpath,$(OCI_HOME)/lib

all: oci_udt_lob oci_udt_obj

oci_udt_lob: oci_udt_lob.c
	$(CC) $(CFLAGS) -o $@ $< $(LDFLAGS)

oci_udt_obj: oci_udt_obj.c
	$(CC) $(CFLAGS) -o $@ $< $(LDFLAGS)

clean:
	rm -f oci_udt_lob oci_udt_obj


