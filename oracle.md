#### HowTo ####
##### Jak sprawdzić ilość miejsca na ASM? #####
``` bash 
export ORACLE_SID=+ASM1A
export ORACLE_HOME=/u01_BSCM_R/crs/oracle/product/11.2.0.3
export PATH=$PATH:/u01_BSCM_R/crs/oracle/product/11.2.0.3/bin

cbsdb:oracle$ asmcmd -p lsdg
State    Type    Rebal  Unbal  Sector  Block       AU  Total_MB  Free_MB  Req_mir_free_MB  Usable_file_MB  Offline_disks  Name
MOUNTED  EXTERN  N      N         512   4096  1048576    102400   102349                0          102349              0  ARCHIVELOG/
MOUNTED  EXTERN  N      N         512   4096  1048576   2097152   132249                0          132249              0  ORADATA/

cbsdb1:oracle$ asmcmd -p lsdg
nie dziala

export ORACLE_SID=+ASM1
source .profile_CSR
```
lub

c

##### Zmiana parametru db_files #####
``` sql SQL> show parameter db_files;
NAME                                 TYPE        VALUE
------------------------------------ ----------- ------------------------------
db_files                             integer     200
SQL> alter system set db_files = 400 scope = spfile;

System altered.

SQL> shutdown immediate;
ORA-01507: database not mounted


ORACLE instance shut down.
SQL> startup;
ORACLE instance started.

Total System Global Area 3221225472 bytes
Fixed Size                  2087416 bytes
Variable Size             939525640 bytes
Database Buffers         2264924160 bytes
Redo Buffers               14688256 bytes
Database mounted.
ORA-01589: must use RESETLOGS or NORESETLOGS option for database open


SQL> show parameter db_files

NAME                                 TYPE        VALUE
------------------------------------ ----------- ------------------------------
db_files  

```

##### Troubleshooting errors #####
``` sql Total System Global Area 8551575552 bytes
Fixed Size                  2245480 bytes
Variable Size            2667580568 bytes
Database Buffers         5855248384 bytes
Redo Buffers               26501120 bytes
ORA-00205: blad w identyfikacji pliku sterujacego, dalsze informacje w
dzienniku alertow

ORA-00210: cannot open the specified control file
ORA-00202: control file: '/u01_DWHVAMO/oradata/DWHVAMO/control01.ctl'
ORA-27086: unable to lock file - already in use
Linux-x86_64 Error: 11: Resource temporarily unavailable

https://oraclehandson.wordpress.com/2014/03/28/database-wont-start-problem-with-controlfile-on-nfs/
```

##### Kill sessions #####
``` sql
SELECT s.sid, s.serial#, s.status, p.spid 
  FROM gv$session s, gv$process p 
 WHERE s.username = 'DWH2'
  AND p.addr(+) = s.paddr
  
begin
 FOR c IN (SELECT s.sid, s.serial# FROM gv$session s WHERE upper(s.username) = 'DWH2')
      LOOP
          dbms_output.put_line('alter system kill session ''' || c.sid || ',' || c.serial# || ''' IMMEDIATE');
          EXECUTE IMMEDIATE 'alter system kill session ''' || c.sid || ',' || c.serial# || ''' IMMEDIATE';
      END LOOP;
end;
 /
```

##### Limit number of db_links #####
``` sql
SQL> alter system set open_links=10 scope=both;
alter system set open_links=0 scope=both
                 *
ERROR at line 1:
ORA-02095: specified initialization parameter 
cannot be modified


SQL> alter system set open_links=10 scope=spfile;

System altered.
```
http://www.oracle-database-tips.com/limit_oracle_database_links.html

##### Restart oracle #####
``` bash 
[oracle@cscdbvamo ~]$ sql

SQL*Plus: Release 10.2.0.4.0 - Production on Thu Jul 26 16:29:54 2012

Copyright (c) 1982, 2007, Oracle.  All Rights Reserved.


Connected to:
Oracle Database 10g Enterprise Edition Release 10.2.0.4.0 - 64bit Production
With the Partitioning, OLAP, Data Mining and Real Application Testing options

SQL> shutdown abort;
ORACLE instance shut down.
SQL> startup;
ORACLE instance started.

Total System Global Area 4294967296 bytes
Fixed Size                  2089432 bytes
Variable Size            2147487272 bytes
Database Buffers         2130706432 bytes
Redo Buffers               14684160 bytes
Database mounted.
Database opened.
```

##### exp/imp #####
``` bash
imp userid=dwh2/dwh2 file= dwh2withmig-config.dmp ignore=y FROMUSER=DWH2 TOUSER=DWH2 buffer=10000000;
expdp BSCM/w3c4n tables=TEST_MG_23453 directory=EXP_DP_TZ dumpfile=EMP.dmp logfile=expdpEMP.log
vimdiff DRC_VERIFY_BSCM1A_23-03-2015 DRC_VERIFY_BSCM1A_20-03-2015 -c 'TOhtml' -c 'w! diff.html' -c 'qa!'
```
#### Tpis&Trics #####
##### proste zapytanie #####
``` sql 
select * from dual;
```

##### Undo retention #####
``` sql 
ALTER SYSTEM SET UNDO_RETENTION = 3600;
SELECT * FROM v$parameter where name like 'u%'
```
http://avdeo.com/2008/02/21/reducing-datafile-size-to-recover-free-space-oracle-database-10g/

##### Check alert.log #####
``` bash  
tail -2000 /u01_BSCM_R/app/oracle/admin/BSCM/bdump/alert_BSCM1A.log | grep -C 50 "Starting up ORACLE RDBMS" 
```

##### Remove jobs ddl #####
``` sql
SELECT 'begin
    DBMS_job.remove('||job||');
END;' FROM User_Jobs WHERE What LIKE '%pDITaskMgr.rRunTaskQueue%'
```
##### Drop user #####
``` sql
--File generated in 2014.09.18
--
--Version: 2015.03.03.1020
--Description: script to drop dwh users of dwhcommon
--
--Author: Pawel Pawelczak
--

BEGIN
  FOR cur_rec IN (select * from dba_users where account_status='OPEN' and default_tablespace='TYTAN_DWHDATA'            )
  LOOP
      dbms_output.put_line('Processing user: ' || cur_rec.username); 
      -- Kill any currently active sessions
      FOR c IN (SELECT s.sid, s.serial# FROM gv$session s WHERE upper(s.username) = cur_rec.username)
      LOOP
          dbms_output.put_line('alter system kill session ''' || c.sid || ',' || c.serial# || ''' IMMEDIATE');
          EXECUTE IMMEDIATE 'alter system kill session ''' || c.sid || ',' || c.serial# || ''' IMMEDIATE';
      END LOOP;

    BEGIN
      IF cur_rec.username IN ('DWHAPP','SA','DWH2','DWH3') THEN
        -- Try to drop the user.
        BEGIN
            dbms_output.put_line('DROP USER "' || cur_rec.username || '"');
            EXECUTE IMMEDIATE 'drop user ' || cur_rec.username || ' cascade';
            EXCEPTION WHEN OTHERS THEN
            IF (SQLCODE = -1940) THEN
            --ignore ORA-01940 'Cannot drop user that is currently connected' exception
               NULL;
            ELSE
               RAISE;
            END IF;
           END;
      ElSE
          dbms_output.put_line('NOT VALID USER: ' || cur_rec.username);
      END IF;
    
    END;
  END LOOP;
END;
/
```
