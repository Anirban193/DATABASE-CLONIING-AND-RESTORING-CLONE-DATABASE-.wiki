HOW TO CLONE DATABASE FROM ONE SERVER TO ANOTHER.

VMBOX 2

FROM WHERE LISTENER IS CONFIGURED AND RMAN BACKUP OF DATABASE AND ARCHIVELOG IS TAKEN;

TERMINAL 1 

[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? orcl
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Oct 2 16:56:35 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area 1140849904 bytes
Fixed Size		    8895728 bytes
Variable Size		  301989888 bytes
Database Buffers	  822083584 bytes
Redo Buffers		    7880704 bytes
Database mounted.
Database opened.
SQL> !lsnrctl start listener

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 02-OCT-2025 16:57:50

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Starting /u01/app/oracle/product/19.0.0/dbhome_1/bin/tnslsnr: please wait...

TNSLSNR for Linux: Version 19.0.0.0.0 - Production
System parameter file is /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Log messages written to /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Listening on: (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=192.168.31.105)(PORT=1521)))

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=192.168.31.105)(PORT=1521)))
STATUS of the LISTENER
------------------------
Alias                     listener
Version                   TNSLSNR for Linux: Version 19.0.0.0.0 - Production
Start Date                02-OCT-2025 16:57:50
Uptime                    0 days 0 hr. 0 min. 0 sec
Trace Level               off
Security                  ON: Local OS Authentication
SNMP                      OFF
Listener Parameter File   /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Listener Log File         /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Listening Endpoints Summary...
  (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=192.168.31.105)(PORT=1521)))
Services Summary...
Service "orcl" has 1 instance(s).
  Instance "orcl", status UNKNOWN, has 1 handler(s) for this service...
The command completed successfully

SQL> !rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Thu Oct 2 16:58:33 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: ORCL (DBID=1741241765)

RMAN> backup database plus archivelog;


Starting backup at 02-OCT-25
current log archived
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=72 device type=DISK
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=5 RECID=1 STAMP=1213462772
channel ORA_DISK_1: starting piece 1 at 02-OCT-25
channel ORA_DISK_1: finished piece 1 at 02-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_02/o1_mf_annnn_TAG20251002T165932_nfwrjx10_.bkp tag=TAG20251002T165932 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:04
Finished backup at 02-OCT-25

Starting backup at 02-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/ORCL/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/ORCL/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/ORCL/undotbs01.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/ORCL/users01.dbf
channel ORA_DISK_1: starting piece 1 at 02-OCT-25
channel ORA_DISK_1: finished piece 1 at 02-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_02/o1_mf_nnndf_TAG20251002T165936_nfwrk0f1_.bkp tag=TAG20251002T165936 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:01:05
Finished backup at 02-OCT-25

Starting backup at 02-OCT-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=6 RECID=2 STAMP=1213462841
channel ORA_DISK_1: starting piece 1 at 02-OCT-25
channel ORA_DISK_1: finished piece 1 at 02-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_02/o1_mf_annnn_TAG20251002T170041_nfwrm1s9_.bkp tag=TAG20251002T170041 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 02-OCT-25

Starting Control File and SPFILE Autobackup at 02-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_02/o1_mf_s_1213462842_nfwrm3dv_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 02-OCT-25

RMAN> 

TERMINAL 2 IN VMBOX 2

[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ pwd
/u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ll
total 10400
-rw-rw----. 1 oracle oinstall     1544 Oct  2 16:56 hc_orcl.dat
-rw-rw----. 1 oracle oinstall     1544 Oct  2 16:51 hc_prod.dat
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall     1113 Oct  2 16:50 initorcl.ora
-rw-r--r--. 1 oracle oinstall     1094 Oct  2 16:20 initprod.ora
-rw-r-----. 1 oracle oinstall       24 Oct  2 16:28 lkORCL
-rw-r-----. 1 oracle oinstall       24 Sep 18 18:53 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Oct  2 16:31 orapworcl
-rw-r-----. 1 oracle oinstall     2048 Oct  2 15:04 orapworcld
-rw-r-----. 1 oracle oinstall     2048 Sep 18 18:55 orapwprod
-rw-r-----. 1 oracle oinstall 10600448 Oct  2 17:00 snapcf_orcl.f
-rw-r-----. 1 oracle oinstall     3584 Oct  2 16:56 spfileorcl.ora
-rw-r-----. 1 oracle oinstall     3584 Oct  2 16:19 spfileprod.ora
[oracle@localhost dbs]$ scp orapworcld oracle@192.168.31.135:/u01/app/oracle/product/19.0.0/dbhome_1/dbs
oracle@192.168.31.135's password: 
orapworcld                                                            100% 2048    92.2KB/s   00:00    
[oracle@localhost dbs]$ rm orapworcld
[oracle@localhost dbs]$ ls -rtl
total 10396
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oinstall       24 Sep 18 18:53 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Sep 18 18:55 orapwprod
-rw-r-----. 1 oracle oinstall     3584 Oct  2 16:19 spfileprod.ora
-rw-r--r--. 1 oracle oinstall     1094 Oct  2 16:20 initprod.ora
-rw-r-----. 1 oracle oinstall       24 Oct  2 16:28 lkORCL
-rw-r-----. 1 oracle oinstall     2048 Oct  2 16:31 orapworcl
-rw-r--r--. 1 oracle oinstall     1113 Oct  2 16:50 initorcl.ora
-rw-rw----. 1 oracle oinstall     1544 Oct  2 16:51 hc_prod.dat
-rw-rw----. 1 oracle oinstall     1544 Oct  2 16:56 hc_orcl.dat
-rw-r-----. 1 oracle oinstall     3584 Oct  2 16:56 spfileorcl.ora
-rw-r-----. 1 oracle oinstall 10600448 Oct  2 17:00 snapcf_orcl.f
[oracle@localhost dbs]$ cp orapworcl orapworclb
[oracle@localhost dbs]$ ls -rtl
total 10400
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oinstall       24 Sep 18 18:53 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Sep 18 18:55 orapwprod
-rw-r-----. 1 oracle oinstall     3584 Oct  2 16:19 spfileprod.ora
-rw-r--r--. 1 oracle oinstall     1094 Oct  2 16:20 initprod.ora
-rw-r-----. 1 oracle oinstall       24 Oct  2 16:28 lkORCL
-rw-r-----. 1 oracle oinstall     2048 Oct  2 16:31 orapworcl
-rw-r--r--. 1 oracle oinstall     1113 Oct  2 16:50 initorcl.ora
-rw-rw----. 1 oracle oinstall     1544 Oct  2 16:51 hc_prod.dat
-rw-rw----. 1 oracle oinstall     1544 Oct  2 16:56 hc_orcl.dat
-rw-r-----. 1 oracle oinstall     3584 Oct  2 16:56 spfileorcl.ora
-rw-r-----. 1 oracle oinstall 10600448 Oct  2 17:00 snapcf_orcl.f
-rw-r-----. 1 oracle oinstall     2048 Oct  2 17:18 orapworclb
[oracle@localhost dbs]$ scp orapworclb oracle@192.168.31.135:/u01/app/oracle/product/19.0.0/dbhome_1/dbs
oracle@192.168.31.135's password: 
orapworclb                                                            100% 2048     1.0MB/s   00:00    
[oracle@localhost dbs]$ 


VMBOX 4 WHERE THE CLONE OF ORCL DATABASE HAS TO BE MADE BY THE NAME OF ORCLB ;

TERMINAL 1 IN VMBOX 4

[oracle@localhost dbs]$ pwd
/u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ll
total 56
-rw-rw----. 1 oracle oinstall 1544 Oct  2 16:06 hc_orcl.dat
-rw-rw----. 1 oracle oinstall 1544 Oct  2 15:30 hc_orcld.dat
-rw-rw----. 1 oracle oinstall 1544 Oct  2 16:04 hc_prod.dat
-rwxr-xr-x. 1 oracle oinstall 3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall   17 Oct  2 17:21 initorclb.ora
-rw-r--r--. 1 oracle oinstall 1113 Oct  2 16:08 initorcl.ora
-rw-r--r--. 1 oracle oinstall 1094 Oct  2 16:05 initprod.ora
-rw-r-----. 1 oracle oinstall   24 Oct  2 13:59 lkORCL
-rw-r-----. 1 oracle oinstall   24 Oct  2 13:46 lkPROD
-rw-r-----. 1 oracle oinstall 2048 Oct  2 14:01 orapworcl
-rw-r-----. 1 oracle oinstall 2048 Oct  2 17:19 orapworclb
-rw-r-----. 1 oracle oinstall 2048 Oct  2 13:48 orapwprod
-rw-r-----. 1 oracle oinstall 3584 Oct  2 16:06 spfileorcl.ora
-rw-r-----. 1 oracle oinstall 3584 Oct  2 16:04 spfileprod.ora
[oracle@localhost dbs]$ cat initorcl.ora
orcl.__data_transfer_cache_size=0
orcl.__db_cache_size=754974720
orcl.__inmemory_ext_roarea=0
orcl.__inmemory_ext_rwarea=0
orcl.__java_pool_size=0
orcl.__large_pool_size=16777216
orcl.__oracle_base='/u01/app/oracle'#ORACLE_BASE set from environment
orcl.__pga_aggregate_target=385875968
orcl.__sga_target=1140850688
orcl.__shared_io_pool_size=67108864
orcl.__shared_pool_size=285212672
orcl.__streams_pool_size=0
orcl.__unified_pga_pool_size=0
*.audit_file_dest='/u01/app/oracle/admin/orcl/adump'
*.audit_trail='db'
*.compatible='19.0.0'
*.control_files='/u01/app/oracle/oradata/ORCL/control01.ctl','/u01/app/oracle/fast_recovery_area/ORCL/control02.ctl'
*.db_block_size=8192
*.db_name='orcl'
*.db_recovery_file_dest='/u01/app/oracle/fast_recovery_area'
*.db_recovery_file_dest_size=8256m
*.diagnostic_dest='/u01/app/oracle'
*.dispatchers='(PROTOCOL=TCP) (SERVICE=orclXDB)'
*.log_archive_format='%t_%s_%r.dbf'
*.nls_language='AMERICAN'
*.nls_territory='AMERICA'
*.open_cursors=300
*.pga_aggregate_target=363m
*.processes=300
*.remote_login_passwordfile='EXCLUSIVE'
*.sga_target=1088m
*.undo_tablespace='UNDOTBS1'
[oracle@localhost dbs]$ mkdir -p /u01/app/oracle/admin/orclb/adump /u01/app/oracle/oradata/ORCLB /u01/app/oracle/fast_recovery_area/ORCLB 
[oracle@localhost dbs]$ 

TERMINAL 2 IN VMBOX 4 WHERE CLONE OF DB ORCL IS MADE BY THE NAME OF ORCLB

oracle@localhost ~]$ pwd
/home/oracle
[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ pwd
/u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ll
total 48
-rw-rw----. 1 oracle oinstall 1544 Oct  2 16:06 hc_orcl.dat
-rw-rw----. 1 oracle oinstall 1544 Oct  2 15:30 hc_orcld.dat
-rw-rw----. 1 oracle oinstall 1544 Oct  2 16:04 hc_prod.dat
-rwxr-xr-x. 1 oracle oinstall 3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall 1113 Oct  2 16:08 initorcl.ora
-rw-r--r--. 1 oracle oinstall 1094 Oct  2 16:05 initprod.ora
-rw-r-----. 1 oracle oinstall   24 Oct  2 13:59 lkORCL
-rw-r-----. 1 oracle oinstall   24 Oct  2 13:46 lkPROD
-rw-r-----. 1 oracle oinstall 2048 Oct  2 14:01 orapworcl
-rw-r-----. 1 oracle oinstall 2048 Oct  2 13:48 orapwprod
-rw-r-----. 1 oracle oinstall 3584 Oct  2 16:06 spfileorcl.ora
-rw-r-----. 1 oracle oinstall 3584 Oct  2 16:04 spfileprod.ora
[oracle@localhost dbs]$ vi /etc/oratab
[oracle@localhost dbs]$ ls -ltr
total 52
-rwxr-xr-x. 1 oracle oinstall 3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oinstall   24 Oct  2 13:46 lkPROD
-rw-r-----. 1 oracle oinstall 2048 Oct  2 13:48 orapwprod
-rw-r-----. 1 oracle oinstall   24 Oct  2 13:59 lkORCL
-rw-r-----. 1 oracle oinstall 2048 Oct  2 14:01 orapworcl
-rw-rw----. 1 oracle oinstall 1544 Oct  2 15:30 hc_orcld.dat
-rw-rw----. 1 oracle oinstall 1544 Oct  2 16:04 hc_prod.dat
-rw-r-----. 1 oracle oinstall 3584 Oct  2 16:04 spfileprod.ora
-rw-r--r--. 1 oracle oinstall 1094 Oct  2 16:05 initprod.ora
-rw-r-----. 1 oracle oinstall 3584 Oct  2 16:06 spfileorcl.ora
-rw-rw----. 1 oracle oinstall 1544 Oct  2 16:06 hc_orcl.dat
-rw-r--r--. 1 oracle oinstall 1113 Oct  2 16:08 initorcl.ora
-rw-r-----. 1 oracle oinstall 2048 Oct  2 17:19 orapworclb
[oracle@localhost dbs]$ vi initorclb.ora
[oracle@localhost dbs]$ vi /etc/oratab
[oracle@localhost dbs]$ . oraenv
ORACLE_SID = [oracle] ? orclb
The Oracle base has been set to /u01/app/oracle
[oracle@localhost dbs]$ tnsping orcl

TNS Ping Utility for Linux: Version 19.0.0.0.0 - Production on 02-OCT-2025 17:22:57

Copyright (c) 1997, 2019, Oracle.  All rights reserved.

Used parameter files:


Used TNSNAMES adapter to resolve the alias
Attempting to contact (DESCRIPTION = (ADDRESS_LIST = (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.31.105)(PORT = 1521))) (CONNECT_DATA = (SERVICE_NAME = orcl)))
OK (0 msec)
[oracle@localhost dbs]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Oct 2 17:23:36 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup nomount;
ORACLE instance started.

Total System Global Area  243268216 bytes
Fixed Size		    8895096 bytes
Variable Size		  180355072 bytes
Database Buffers	   50331648 bytes
Redo Buffers		    3686400 bytes
SQL> !
[oracle@localhost dbs]$ rman target sys/oracle@orcl

Recovery Manager: Release 19.0.0.0.0 - Production on Thu Oct 2 17:28:51 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: ORCL (DBID=1741241765)

RMAN> connect auxiliary sys/oracle

connected to auxiliary database: ORCL (not mounted)

RMAN> RUN {
    DUPLICATE DATABASE TO orclb FROM ACTIVE DATABASE
    SPFILE
    PARAMETER_VALUE_CONVERT('orcl','orclb')
    SET DB_FILE_NAME_CONVERT='/u01/app/oracle/oradata/ORCL/','/u01/app/oracle/oradata/ORCLB/'
    SET LOG_FILE_NAME_CONVERT='/u01/app/oracle/oradata/ORCL/','/u01/app/oracle/oradata/ORCLB/'
    SET CONTROL_FILES='/u01/app/oracle/oradata/ORCLB/control01.ctl','/u01/app/oracle/fast_recovery_area/ORCLB/control02.ctl'
    SET DB_NAME ='orclb'
    NOFILENAMECHECK;
}2> 3> 4> 5> 6> 7> 8> 9> 10> 

Starting Duplicate Db at 02-OCT-25
using target database control file instead of recovery catalog
allocated channel: ORA_AUX_DISK_1
channel ORA_AUX_DISK_1: SID=39 device type=DISK
current log archived

contents of Memory Script:
{
   restore clone from service  'orcl' spfile to 
 '/u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileorclb.ora';
   sql clone "alter system set spfile= ''/u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileorclb.ora''";
}
executing Memory Script

Starting restore at 02-OCT-25
using channel ORA_AUX_DISK_1

channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: restoring SPFILE
output file name=/u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileorclb.ora
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
Finished restore at 02-OCT-25

sql statement: alter system set spfile= ''/u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileorclb.ora''

contents of Memory Script:
{
   sql clone "alter system set  db_name = 
 ''ORCLB'' comment=
 ''duplicate'' scope=spfile";
   sql clone "alter system set  audit_file_dest = 
 ''/u01/app/oracle/admin/orclb/adump'' comment=
 '''' scope=spfile";
   sql clone "alter system set  dispatchers = 
 ''(PROTOCOL=TCP) (SERVICE=orclbXDB)'' comment=
 '''' scope=spfile";
   sql clone "alter system set  db_file_name_convert = 
 ''/u01/app/oracle/oradata/ORCL/'', ''/u01/app/oracle/oradata/ORCLB/'' comment=
 '''' scope=spfile";
   sql clone "alter system set  LOG_FILE_NAME_CONVERT = 
 ''/u01/app/oracle/oradata/ORCL/'', ''/u01/app/oracle/oradata/ORCLB/'' comment=
 '''' scope=spfile";
   sql clone "alter system set  CONTROL_FILES = 
 ''/u01/app/oracle/oradata/ORCLB/control01.ctl'', ''/u01/app/oracle/fast_recovery_area/ORCLB/control02.ctl'' comment=
 '''' scope=spfile";
   sql clone "alter system set  db_name = 
 ''orclb'' comment=
 '''' scope=spfile";
   shutdown clone immediate;
   startup clone nomount;
}
executing Memory Script

sql statement: alter system set  db_name =  ''ORCLB'' comment= ''duplicate'' scope=spfile

sql statement: alter system set  audit_file_dest =  ''/u01/app/oracle/admin/orclb/adump'' comment= '''' scope=spfile

sql statement: alter system set  dispatchers =  ''(PROTOCOL=TCP) (SERVICE=orclbXDB)'' comment= '''' scope=spfile

sql statement: alter system set  db_file_name_convert =  ''/u01/app/oracle/oradata/ORCL/'', ''/u01/app/oracle/oradata/ORCLB/'' comment= '''' scope=spfile

sql statement: alter system set  LOG_FILE_NAME_CONVERT =  ''/u01/app/oracle/oradata/ORCL/'', ''/u01/app/oracle/oradata/ORCLB/'' comment= '''' scope=spfile

sql statement: alter system set  CONTROL_FILES =  ''/u01/app/oracle/oradata/ORCLB/control01.ctl'', ''/u01/app/oracle/fast_recovery_area/ORCLB/control02.ctl'' comment= '''' scope=spfile

sql statement: alter system set  db_name =  ''orclb'' comment= '''' scope=spfile

Oracle instance shut down

connected to auxiliary database (not started)
Oracle instance started

Total System Global Area    1140849904 bytes

Fixed Size                     8895728 bytes
Variable Size                301989888 bytes
Database Buffers             822083584 bytes
Redo Buffers                   7880704 bytes

contents of Memory Script:
{
   sql clone "alter system set  db_name = 
 ''ORCL'' comment=
 ''Modified by RMAN duplicate'' scope=spfile";
   sql clone "alter system set  db_unique_name = 
 ''orclb'' comment=
 ''Modified by RMAN duplicate'' scope=spfile";
   shutdown clone immediate;
   startup clone force nomount
   restore clone from service  'orcl' primary controlfile;
   alter clone database mount;
}
executing Memory Script

sql statement: alter system set  db_name =  ''ORCL'' comment= ''Modified by RMAN duplicate'' scope=spfile

sql statement: alter system set  db_unique_name =  ''orclb'' comment= ''Modified by RMAN duplicate'' scope=spfile

Oracle instance shut down

Oracle instance started

Total System Global Area    1140849904 bytes

Fixed Size                     8895728 bytes
Variable Size                301989888 bytes
Database Buffers             822083584 bytes
Redo Buffers                   7880704 bytes

Starting restore at 02-OCT-25
allocated channel: ORA_AUX_DISK_1
channel ORA_AUX_DISK_1: SID=34 device type=DISK

channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: restoring control file
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
output file name=/u01/app/oracle/oradata/ORCLB/control01.ctl
output file name=/u01/app/oracle/fast_recovery_area/ORCLB/control02.ctl
Finished restore at 02-OCT-25

database mounted

contents of Memory Script:
{
   set newname for datafile  1 to 
 "/u01/app/oracle/oradata/ORCLB/system01.dbf";
   set newname for datafile  3 to 
 "/u01/app/oracle/oradata/ORCLB/sysaux01.dbf";
   set newname for datafile  4 to 
 "/u01/app/oracle/oradata/ORCLB/undotbs01.dbf";
   set newname for datafile  7 to 
 "/u01/app/oracle/oradata/ORCLB/users01.dbf";
   restore
   from  nonsparse   from service 
 'orcl'   clone database
   ;
   sql 'alter system archive log current';
}
executing Memory Script

executing command: SET NEWNAME

executing command: SET NEWNAME

executing command: SET NEWNAME

executing command: SET NEWNAME

Starting restore at 02-OCT-25
using channel ORA_AUX_DISK_1

channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00001 to /u01/app/oracle/oradata/ORCLB/system01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:35
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00003 to /u01/app/oracle/oradata/ORCLB/sysaux01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:25
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00004 to /u01/app/oracle/oradata/ORCLB/undotbs01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:16
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00007 to /u01/app/oracle/oradata/ORCLB/users01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
Finished restore at 02-OCT-25

sql statement: alter system archive log current
current log archived

contents of Memory Script:
{
   restore clone force from service  'orcl' 
           archivelog from scn  2035547;
   switch clone datafile all;
}
executing Memory Script

Starting restore at 02-OCT-25
using channel ORA_AUX_DISK_1

channel ORA_AUX_DISK_1: starting archived log restore to default destination
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: restoring archived log
archived log thread=1 sequence=8
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
channel ORA_AUX_DISK_1: starting archived log restore to default destination
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: restoring archived log
archived log thread=1 sequence=9
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
Finished restore at 02-OCT-25

datafile 1 switched to datafile copy
input datafile copy RECID=5 STAMP=1213465269 file name=/u01/app/oracle/oradata/ORCLB/system01.dbf
datafile 3 switched to datafile copy
input datafile copy RECID=6 STAMP=1213465269 file name=/u01/app/oracle/oradata/ORCLB/sysaux01.dbf
datafile 4 switched to datafile copy
input datafile copy RECID=7 STAMP=1213465269 file name=/u01/app/oracle/oradata/ORCLB/undotbs01.dbf
datafile 7 switched to datafile copy
input datafile copy RECID=8 STAMP=1213465269 file name=/u01/app/oracle/oradata/ORCLB/users01.dbf

contents of Memory Script:
{
   set until scn  2035730;
   recover
   clone database
    delete archivelog
   ;
}
executing Memory Script

executing command: SET until clause

Starting recover at 02-OCT-25
using channel ORA_AUX_DISK_1

starting media recovery

archived log for thread 1 with sequence 8 is already on disk as file /u01/app/oracle/fast_recovery_area/ORCLB/archivelog/2025_10_02/o1_mf_1_8_nfwtytw1_.arc
archived log for thread 1 with sequence 9 is already on disk as file /u01/app/oracle/fast_recovery_area/ORCLB/archivelog/2025_10_02/o1_mf_1_9_nfwtyvy2_.arc
archived log file name=/u01/app/oracle/fast_recovery_area/ORCLB/archivelog/2025_10_02/o1_mf_1_8_nfwtytw1_.arc thread=1 sequence=8
archived log file name=/u01/app/oracle/fast_recovery_area/ORCLB/archivelog/2025_10_02/o1_mf_1_9_nfwtyvy2_.arc thread=1 sequence=9
media recovery complete, elapsed time: 00:00:01
Finished recover at 02-OCT-25

contents of Memory Script:
{
   delete clone force archivelog all;
}
executing Memory Script

released channel: ORA_AUX_DISK_1
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=58 device type=DISK
deleted archived log
archived log file name=/u01/app/oracle/fast_recovery_area/ORCLB/archivelog/2025_10_02/o1_mf_1_8_nfwtytw1_.arc RECID=1 STAMP=1213465266
deleted archived log
archived log file name=/u01/app/oracle/fast_recovery_area/ORCLB/archivelog/2025_10_02/o1_mf_1_9_nfwtyvy2_.arc RECID=2 STAMP=1213465267
Deleted 2 objects

Oracle instance started

Total System Global Area    1140849904 bytes

Fixed Size                     8895728 bytes
Variable Size                301989888 bytes
Database Buffers             822083584 bytes
Redo Buffers                   7880704 bytes

contents of Memory Script:
{
   sql clone "alter system set  db_name = 
 ''ORCLB'' comment=
 ''Reset to original value by RMAN'' scope=spfile";
   sql clone "alter system reset  db_unique_name scope=spfile";
}
executing Memory Script

sql statement: alter system set  db_name =  ''ORCLB'' comment= ''Reset to original value by RMAN'' scope=spfile

sql statement: alter system reset  db_unique_name scope=spfile
Oracle instance started

Total System Global Area    1140849904 bytes

Fixed Size                     8895728 bytes
Variable Size                301989888 bytes
Database Buffers             822083584 bytes
Redo Buffers                   7880704 bytes
sql statement: CREATE CONTROLFILE REUSE SET DATABASE "ORCLB" RESETLOGS ARCHIVELOG 
  MAXLOGFILES     16
  MAXLOGMEMBERS      3
  MAXDATAFILES      100
  MAXINSTANCES     8
  MAXLOGHISTORY      292
 LOGFILE
  GROUP     1 ( '/u01/app/oracle/oradata/ORCLB/redo01.log' ) SIZE 200 M  REUSE,
  GROUP     2 ( '/u01/app/oracle/oradata/ORCLB/redo02.log' ) SIZE 200 M  REUSE,
  GROUP     3 ( '/u01/app/oracle/oradata/ORCLB/redo03.log' ) SIZE 200 M  REUSE
 DATAFILE
  '/u01/app/oracle/oradata/ORCLB/system01.dbf'
 CHARACTER SET AL32UTF8


contents of Memory Script:
{
   set newname for tempfile  1 to 
 "/u01/app/oracle/oradata/ORCLB/temp01.dbf";
   switch clone tempfile all;
   catalog clone datafilecopy  "/u01/app/oracle/oradata/ORCLB/sysaux01.dbf", 
 "/u01/app/oracle/oradata/ORCLB/undotbs01.dbf", 
 "/u01/app/oracle/oradata/ORCLB/users01.dbf";
   switch clone datafile all;
}
executing Memory Script

executing command: SET NEWNAME

renamed tempfile 1 to /u01/app/oracle/oradata/ORCLB/temp01.dbf in control file

cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/ORCLB/sysaux01.dbf RECID=1 STAMP=1213465295
cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/ORCLB/undotbs01.dbf RECID=2 STAMP=1213465295
cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/ORCLB/users01.dbf RECID=3 STAMP=1213465295

datafile 3 switched to datafile copy
input datafile copy RECID=1 STAMP=1213465295 file name=/u01/app/oracle/oradata/ORCLB/sysaux01.dbf
datafile 4 switched to datafile copy
input datafile copy RECID=2 STAMP=1213465295 file name=/u01/app/oracle/oradata/ORCLB/undotbs01.dbf
datafile 7 switched to datafile copy
input datafile copy RECID=3 STAMP=1213465295 file name=/u01/app/oracle/oradata/ORCLB/users01.dbf

contents of Memory Script:
{
   Alter clone database open resetlogs;
}
executing Memory Script

database opened
Finished Duplicate Db at 02-OCT-25

RMAN> 





