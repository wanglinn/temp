-- Run as the schema owner before running the C program.
-- If these objects already exist, drop them explicitly first.

CREATE TYPE OCI_LOB_DEMO_T AS OBJECT
(
    C_DATA CLOB,
    N_DATA NCLOB
);
/

CREATE TABLE OCI_LOB_DEMO_TAB
(
    ID NUMBER(10) PRIMARY KEY,
    V  OCI_LOB_DEMO_T
);
/



/*
 * OCI UDT + CLOB/NCLOB demo.
 *
 * Demonstrates SQLT_NTY + OCITypeByName + OCIObjectNew +
 * OCIObjectSetAttr + OCIBindObject + OCIDefineObject +
 * OCIObjectGetAttr + OCILobRead2/Write2.
 *
 * Build against Oracle OCI SDK. This source is intentionally a focused
 * demonstration; compile/run against the target Oracle client/server version.
 */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <oci.h>

#define TYPE_NAME "OCI_LOB_DEMO_T"
#define TABLE_NAME "OCI_LOB_DEMO_TAB"
#define TEST_ID 1001

#define OCI_CHECK(call) do { \
    sword _rc = (call); \
    if (_rc != OCI_SUCCESS && _rc != OCI_SUCCESS_WITH_INFO) { \
        fprintf(stderr, "OCI failure at %s:%d: %s returned %d\n", \
                __FILE__, __LINE__, #call, (int)_rc); \
        print_oci_error(errhp); \
        goto cleanup; \
    } \
} while (0)

static void print_oci_error(OCIError *errhp)
{
    sb4 code = 0;
    text msg[1024];
    if (!errhp) return;
    if (OCIErrorGet(errhp, 1, NULL, &code, msg, sizeof(msg),
                    OCI_HTYPE_ERROR) == OCI_SUCCESS)
        fprintf(stderr, "  ORA-%05d: %s\n", (int)code, (char *)msg);
}

static int exec_sql(OCISvcCtx *svc, OCIError *errhp, const char *sql)
{
    OCIStmt *stmt = NULL;
    sword rc;
    rc = OCIHandleAlloc((dvoid *)svc, (dvoid **)&stmt,
                        OCI_HTYPE_STMT, 0, NULL);
    if (rc != OCI_SUCCESS) return 0;
    rc = OCIStmtPrepare(stmt, errhp, (const OraText *)sql,
                        (ub4)strlen(sql), OCI_NTV_SYNTAX, OCI_DEFAULT);
    if (rc == OCI_SUCCESS)
        rc = OCIStmtExecute(svc, stmt, errhp, 1, 0, NULL, NULL, OCI_DEFAULT);
    if (rc != OCI_SUCCESS && rc != OCI_SUCCESS_WITH_INFO)
        print_oci_error(errhp);
    OCIHandleFree((dvoid *)stmt, OCI_HTYPE_STMT);
    return rc == OCI_SUCCESS || rc == OCI_SUCCESS_WITH_INFO;
}

static int write_lob(OCISvcCtx *svc, OCIError *errhp,
                     OCILobLocator *loc, const char *utf8,
                     ub1 csfrm)
{
    oraub8 byte_amt = (oraub8)strlen(utf8);
    /* The UTF-8 test string 中国 has two Unicode characters. */
    oraub8 char_amt = 2;
    return OCILobWrite2(svc, errhp, loc, &byte_amt, &char_amt, 1,
                        (void *)utf8, (oraub8)strlen(utf8),
                        OCI_ONE_PIECE, NULL, NULL, OCI_UTF8ID, csfrm)
           == OCI_SUCCESS;
}

static int read_lob(OCISvcCtx *svc, OCIError *errhp,
                    OCILobLocator *loc, ub1 csfrm,
                    char *out, size_t out_cap,
                    oraub8 *out_chars, oraub8 *out_bytes)
{
    oraub8 bytes = (oraub8)(out_cap - 1);
    oraub8 chars = 32;
    sword rc;
    memset(out, 0, out_cap);
    rc = OCILobRead2(svc, errhp, loc, &bytes, &chars, 1,
                     out, (oraub8)(out_cap - 1), OCI_ONE_PIECE,
                     NULL, NULL, OCI_UTF8ID, csfrm);
    if (rc != OCI_SUCCESS && rc != OCI_SUCCESS_WITH_INFO) {
        print_oci_error(errhp);
        return 0;
    }
    out[bytes < out_cap ? (size_t)bytes : out_cap - 1] = '\0';
    *out_chars = chars;
    *out_bytes = bytes;
    return 1;
}

int main(int argc, char **argv)
{
    OCIEnv *envhp = NULL;
    OCIError *errhp = NULL;
    OCIServer *srvhp = NULL;
    OCISvcCtx *svchp = NULL;
    OCISession *authp = NULL;
    OCIType *tdo = NULL;
    OCIStmt *stmt = NULL;
    OCIBind *bindp = NULL;
    OCIDefine *defnp = NULL;

    OCILobLocator *clob_loc = NULL;       /* input temporary CLOB */
    OCILobLocator *nclob_loc = NULL;      /* input temporary NCLOB */
    OCILobLocator *fetched_clob_loc = NULL;
    OCILobLocator *fetched_nclob_loc = NULL;
    void *obj = NULL;
    void *obj_ind = NULL;
    void *bind_obj = NULL;
    void *bind_ind = NULL;
    void *fetched_obj = NULL;
    void *fetched_ind = NULL;

    int connected = 0;
    int rc_exit = 1;
    sword rc;
    sb4 id = TEST_ID;
    const char *user, *password, *connect_string;
    const OraText *attr_names[1];
    ub4 attr_lengths[1];
    OCIInd attr_status = OCI_IND_NOTNULL;

    char cbuf[128], nbuf[128];
    oraub8 cchars = 0, cbytes = 0, nchars = 0, nbytes = 0;

    if (argc != 4) {
        fprintf(stderr, "Usage: %s <user> <password> <connect_string>\n", argv[0]);
        return 2;
    }
    user = argv[1];
    password = argv[2];
    connect_string = argv[3];

    OCI_CHECK(OCIEnvCreate(&envhp, OCI_THREADED | OCI_OBJECT,
                           NULL, NULL, NULL, NULL, 0, NULL));
    OCI_CHECK(OCIHandleAlloc(envhp, (dvoid **)&errhp,
                             OCI_HTYPE_ERROR, 0, NULL));
    OCI_CHECK(OCIHandleAlloc(envhp, (dvoid **)&srvhp,
                             OCI_HTYPE_SERVER, 0, NULL));
    OCI_CHECK(OCIHandleAlloc(envhp, (dvoid **)&svchp,
                             OCI_HTYPE_SVCCTX, 0, NULL));
    OCI_CHECK(OCIHandleAlloc(envhp, (dvoid **)&authp,
                             OCI_HTYPE_SESSION, 0, NULL));

    OCI_CHECK(OCIServerAttach(srvhp, errhp,
                              (const OraText *)connect_string,
                              (sb4)strlen(connect_string), OCI_DEFAULT));
    OCI_CHECK(OCIAttrSet(svchp, OCI_HTYPE_SVCCTX, srvhp, 0,
                         OCI_ATTR_SERVER, errhp));
    OCI_CHECK(OCIAttrSet(authp, OCI_HTYPE_SESSION, (dvoid *)user,
                         (ub4)strlen(user), OCI_ATTR_USERNAME, errhp));
    OCI_CHECK(OCIAttrSet(authp, OCI_HTYPE_SESSION, (dvoid *)password,
                         (ub4)strlen(password), OCI_ATTR_PASSWORD, errhp));
    OCI_CHECK(OCISessionBegin(svchp, errhp, authp, OCI_CRED_RDBMS, OCI_DEFAULT));
    OCI_CHECK(OCIAttrSet(svchp, OCI_HTYPE_SVCCTX, authp, 0,
                         OCI_ATTR_SESSION, errhp));
    connected = 1;

    /* Resolve the named SQL object type to its TDO. */
    OCI_CHECK(OCITypeByName(envhp, errhp, svchp, NULL, 0,
                            (const text *)TYPE_NAME,
                            (ub4)strlen(TYPE_NAME), NULL, 0,
                            OCI_DURATION_SESSION, OCI_TYPEGET_HEADER, &tdo));
    if (!tdo) {
        fprintf(stderr, "OCITypeByName returned a NULL TDO\n");
        goto cleanup;
    }

    /* Allocate LOB locator descriptors and create temporary LOBs.
       CLOB uses database character form; NCLOB uses national character form. */
    OCI_CHECK(OCIDescriptorAlloc(envhp, (dvoid **)&clob_loc,
                                 OCI_DTYPE_LOB, 0, NULL));
    OCI_CHECK(OCIDescriptorAlloc(envhp, (dvoid **)&nclob_loc,
                                 OCI_DTYPE_LOB, 0, NULL));
    OCI_CHECK(OCILobCreateTemporary(svchp, errhp, clob_loc, OCI_DEFAULT,
                                    SQLCS_IMPLICIT, OCI_TEMP_CLOB, TRUE,
                                    OCI_DURATION_SESSION));
    OCI_CHECK(OCILobCreateTemporary(svchp, errhp, nclob_loc, OCI_DEFAULT,
                                    SQLCS_NCHAR, OCI_TEMP_CLOB, TRUE,
                                    OCI_DURATION_SESSION));
    if (!write_lob(svchp, errhp, clob_loc, "中国", SQLCS_IMPLICIT) ||
        !write_lob(svchp, errhp, nclob_loc, "中国", SQLCS_NCHAR)) {
        fprintf(stderr, "Failed writing temporary CLOB/NCLOB\n");
        goto cleanup;
    }

    /* Create a transient object instance, then set its LOB attributes. */
    OCI_CHECK(OCIObjectNew(envhp, errhp, svchp, OCI_TYPECODE_OBJECT,
                           tdo, NULL, OCI_DURATION_SESSION, TRUE, &obj));
    OCI_CHECK(OCIObjectGetInd(envhp, errhp, obj, &obj_ind));

    attr_names[0] = (const OraText *)"C_DATA";
    attr_lengths[0] = 6;
    OCI_CHECK(OCIObjectSetAttr(envhp, errhp, obj, obj_ind, tdo,
                               attr_names, attr_lengths, 1, NULL, 0,
                               attr_status, NULL, &clob_loc));

    attr_names[0] = (const OraText *)"N_DATA";
    attr_lengths[0] = 6;
    OCI_CHECK(OCIObjectSetAttr(envhp, errhp, obj, obj_ind, tdo,
                               attr_names, attr_lengths, 1, NULL, 0,
                               attr_status, NULL, &nclob_loc));

    /* INSERT the whole named datatype using SQLT_NTY + OCIBindObject. */
    OCI_CHECK(OCIHandleAlloc(envhp, (dvoid **)&stmt,
                             OCI_HTYPE_STMT, 0, NULL));
    {
        const char *sql = "INSERT INTO " TABLE_NAME " (ID, V) VALUES (:id, :obj)";
        OCI_CHECK(OCIStmtPrepare(stmt, errhp, (const OraText *)sql,
                                 (ub4)strlen(sql), OCI_NTV_SYNTAX, OCI_DEFAULT));
    }
    OCI_CHECK(OCIBindByName(stmt, &bindp, errhp, (OraText *)":id", 3,
                            &id, sizeof(id), SQLT_INT,
                            NULL, NULL, NULL, 0, NULL, OCI_DEFAULT));
    OCI_CHECK(OCIBindByName(stmt, &bindp, errhp, (OraText *)":obj", 4,
                            NULL, 0, SQLT_NTY,
                            NULL, NULL, NULL, 0, NULL, OCI_DEFAULT));
    bind_obj = obj;
    bind_ind = obj_ind;
    OCI_CHECK(OCIBindObject(bindp, errhp, tdo, &bind_obj, NULL,
                            &bind_ind, NULL));
    OCI_CHECK(OCIStmtExecute(svchp, stmt, errhp, 1, 0,
                             NULL, NULL, OCI_DEFAULT));
    OCIHandleFree((dvoid *)stmt, OCI_HTYPE_STMT);
    stmt = NULL;

    OCI_CHECK(OCITransCommit(svchp, errhp, OCI_DEFAULT));

    /* SELECT the object column. Define it as SQLT_NTY and attach its TDO. */
    OCI_CHECK(OCIHandleAlloc(envhp, (dvoid **)&stmt,
                             OCI_HTYPE_STMT, 0, NULL));
    {
        const char *sql = "SELECT V FROM " TABLE_NAME " WHERE ID = :id";
        OCI_CHECK(OCIStmtPrepare(stmt, errhp, (const OraText *)sql,
                                 (ub4)strlen(sql), OCI_NTV_SYNTAX, OCI_DEFAULT));
    }
    OCI_CHECK(OCIBindByName(stmt, &bindp, errhp, (OraText *)":id", 3,
                            &id, sizeof(id), SQLT_INT,
                            NULL, NULL, NULL, 0, NULL, OCI_DEFAULT));
    OCI_CHECK(OCIDefineByPos(stmt, &defnp, errhp, 1, NULL, 0, SQLT_NTY,
                             NULL, NULL, NULL, OCI_DEFAULT));
    OCI_CHECK(OCIDefineObject(defnp, errhp, tdo, &fetched_obj, NULL,
                              &fetched_ind, NULL));
    OCI_CHECK(OCIStmtExecute(svchp, stmt, errhp, 0, 0,
                             NULL, NULL, OCI_DEFAULT));
    rc = OCIStmtFetch2(stmt, errhp, 1, OCI_FETCH_NEXT, 0, OCI_DEFAULT);
    if (rc != OCI_SUCCESS && rc != OCI_SUCCESS_WITH_INFO) {
        fprintf(stderr, "No row fetched\n");
        print_oci_error(errhp);
        goto cleanup;
    }

    /* Extract the two locator attributes from the fetched UDT object. */
    attr_names[0] = (const OraText *)"C_DATA";
    attr_lengths[0] = 6;
    {
        void *attr_value = NULL;
        OCIInd null_status = OCI_IND_NULL;
        OCI_CHECK(OCIObjectGetAttr(envhp, errhp, fetched_obj, fetched_ind,
                                   tdo, attr_names, attr_lengths, 1,
                                   NULL, 0, &null_status, NULL,
                                   &attr_value, NULL));
        if (null_status == OCI_IND_NULL || !attr_value) {
            fprintf(stderr, "C_DATA is NULL\n");
            goto cleanup;
        }
        fetched_clob_loc = *(OCILobLocator **)attr_value;
    }

    attr_names[0] = (const OraText *)"N_DATA";
    attr_lengths[0] = 6;
    {
        void *attr_value = NULL;
        OCIInd null_status = OCI_IND_NULL;
        OCI_CHECK(OCIObjectGetAttr(envhp, errhp, fetched_obj, fetched_ind,
                                   tdo, attr_names, attr_lengths, 1,
                                   NULL, 0, &null_status, NULL,
                                   &attr_value, NULL));
        if (null_status == OCI_IND_NULL || !attr_value) {
            fprintf(stderr, "N_DATA is NULL\n");
            goto cleanup;
        }
        fetched_nclob_loc = *(OCILobLocator **)attr_value;
    }

    if (!read_lob(svchp, errhp, fetched_clob_loc, SQLCS_IMPLICIT,
                  cbuf, sizeof(cbuf), &cchars, &cbytes) ||
        !read_lob(svchp, errhp, fetched_nclob_loc, SQLCS_NCHAR,
                  nbuf, sizeof(nbuf), &nchars, &nbytes))
        goto cleanup;

    printf("CLOB : text=%s chars=%llu UTF8_bytes=%llu\n",
           cbuf, (unsigned long long)cchars, (unsigned long long)cbytes);
    printf("NCLOB: text=%s chars=%llu UTF8_bytes=%llu\n",
           nbuf, (unsigned long long)nchars, (unsigned long long)nbytes);

    if (strcmp(cbuf, "中国") != 0 || strcmp(nbuf, "中国") != 0 ||
        cchars != 2 || nchars != 2) {
        fprintf(stderr, "Verification failed\n");
        goto cleanup;
    }
    printf("UDT bind/define + CLOB/NCLOB verification: PASS\n");
    rc_exit = 0;

cleanup:
    if (stmt) OCIHandleFree((dvoid *)stmt, OCI_HTYPE_STMT);

    /* Temporary LOBs are session-duration in this demo; free explicitly
       when the descriptors still refer to the created temporary LOBs. */
    if (svchp && errhp && clob_loc)
        OCILobFreeTemporary(svchp, errhp, clob_loc);
    if (svchp && errhp && nclob_loc)
        OCILobFreeTemporary(svchp, errhp, nclob_loc);

    if (connected) {
        OCITransRollback(svchp, errhp, OCI_DEFAULT);
        OCISessionEnd(svchp, errhp, authp, OCI_DEFAULT);
    }
    if (srvhp && errhp)
        OCIServerDetach(srvhp, errhp, OCI_DEFAULT);

    if (clob_loc) OCIDescriptorFree(clob_loc, OCI_DTYPE_LOB);
    if (nclob_loc) OCIDescriptorFree(nclob_loc, OCI_DTYPE_LOB);
    if (authp) OCIHandleFree(authp, OCI_HTYPE_SESSION);
    if (svchp) OCIHandleFree(svchp, OCI_HTYPE_SVCCTX);
    if (srvhp) OCIHandleFree(srvhp, OCI_HTYPE_SERVER);
    if (errhp) OCIHandleFree(errhp, OCI_HTYPE_ERROR);
    if (envhp) OCIHandleFree(envhp, OCI_HTYPE_ENV);
    return rc_exit;
}
