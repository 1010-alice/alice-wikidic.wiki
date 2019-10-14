> Unified Audit (ORACLE 12c New Feature)
<hr/>

* ### Enable/Disable CHECK

select value from v$option where parameter = 'Unified Auditing'; ---- (Default : false)

* ### Setting Value

`Audit Memory queue size` : **unified_audit_sga_queue_size** --> 1048576 byte(default)

>정책 적용 세부 조회 : AUDIT_UNIFIED_POLICIES

>정책 적용 계정 조회 : AUDIT_UNIFIED_ENABLED_POLICIES

>로그 기록 : UNIFIED_AUDIT_TRAIL

>감사 정책 설정 : DBA_AUDIT_MGMT_CONFIG_PARAM

<br>

* ### 처리 Package

`DBMS_AUDIT_MGMT` [oracle_doc](https://docs.oracle.com/database/121/ARPLS/d_audit_mgmt.htm#ARPLS241)

<br>

* ### 활성화

>Before you begin
>>You must have the AUDIT_SYSTEM system privilege or the AUDIT_ADMIN role to complete the following steps.
Procedure

1. Shut down the Oracle database by connecting to the database with SQLplus, and then type the following command:

`shutdown immediate`

2. Stop the Oracle listener service by typing the following command:

`lsnrctl stop`


3. Relink Oracle DB with the uniaud option by typing the following commands:
cd $ORACLE_HOME/rdbms/lib

`make -f ins_rdbms.mk uniaud_on ioracle`

4. Restart the Oracle database by connecting to the database with SQLplus, and then type the following command:

`startup`

5. Restart the Oracle listener service by typing the following command:

`lsnrctl start`


To verify that unified auditing is enabled, connect to the Oracle database with SQLplus, and then type the following command:

`select * from v$option where PARAMETER = 'Unified Auditing';`

Verify that the command returns one row with VALUE equal to "TRUE".


![](https://docs.oracle.com/database/121/SQLRF/img/create_audit_policy.gif)

![](https://docs.oracle.com/database/121/SQLRF/img/create_audit_policy.gif)