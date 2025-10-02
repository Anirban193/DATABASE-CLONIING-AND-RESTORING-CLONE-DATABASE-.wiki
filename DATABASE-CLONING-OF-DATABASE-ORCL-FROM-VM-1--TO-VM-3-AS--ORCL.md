HOW TO CLONE DATABASE FROM ONE SERVER TO ANOTHER.

VMBOX 1

FROM WHERE LISTENER IS CONFIGURED AND RMAN BACKUP OF DATABASE AND ARCHIVELOG IS TAKEN;

TERMINAL 1

[oracle@localhost ~]$ cat /etc/oratab
#



# This file is used by ORACLE utilities.  It is created by root.sh
# and updated by either Database Configuration Assistant while creating
# a database or ASM Configuration Assistant while creating ASM instance.

# A colon, ':', is used as the field terminator.  A new line terminates
# the entry.  Lines beginning with a pound sign, '#', are comments.
#
# Entries are of the form:
#   $ORACLE_SID:$ORACLE_HOME:<N|Y>:
#
# The first and second fields are the system identifier and home
# directory of the database respectively.  The third field indicates
# to the dbstart utility that the database should , "Y", or should not,
# "N", be brought up at system boot time.
#
# Multiple entries with the same $ORACLE_SID are not allowed.
#
#
orcl:/u01/app/oracle/product/19.0.0/dbhome_1:N
prod:/u01/app/oracle/product/19.0.0/dbhome_1:N
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? orcl
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Oct 2 19:03:25 2025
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
SQL> !netmgr

SQL> !lsnrctl start listener1

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 02-OCT-2025 19:09:51

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Starting /u01/app/oracle/product/19.0.0/dbhome_1/bin/tnslsnr: please wait...

TNSLSNR for Linux: Version 19.0.0.0.0 - Production
System parameter file is /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Log messages written to /u01/app/oracle/diag/tnslsnr/localhost/listener1/alert/log.xml
Listening on: (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=192.168.31.98)(PORT=1522)))

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=192.168.31.98)(PORT=1522)))
STATUS of the LISTENER
------------------------
Alias                     listener1
Version                   TNSLSNR for Linux: Version 19.0.0.0.0 - Production
Start Date                02-OCT-2025 19:09:51
Uptime                    0 days 0 hr. 0 min. 0 sec
Trace Level               off
Security                  ON: Local OS Authentication
SNMP                      OFF
Listener Parameter File   /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Listener Log File         /u01/app/oracle/diag/tnslsnr/localhost/listener1/alert/log.xml
Listening Endpoints Summary...
  (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=192.168.31.98)(PORT=1522)))
Services Summary...
Service "orcl" has 1 instance(s).
  Instance "orcl", status UNKNOWN, has 1 handler(s) for this service...
The command completed successfully

SQL> !rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Thu Oct 2 19:10:17 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: ORCL (DBID=1740999303)

RMAN> backup database plus archivelog;


Starting backup at 02-OCT-25
current log archived
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=106 device type=DISK
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=5 RECID=1 STAMP=1213470664
channel ORA_DISK_1: starting piece 1 at 02-OCT-25
channel ORA_DISK_1: finished piece 1 at 02-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_02/o1_mf_annnn_TAG20251002T191105_nfx07krx_.bkp tag=TAG20251002T191105 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:03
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
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_02/o1_mf_nnndf_TAG20251002T191109_nfx07o74_.bkp tag=TAG20251002T191109 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:01:05
Finished backup at 02-OCT-25

Starting backup at 02-OCT-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=6 RECID=2 STAMP=1213470734
channel ORA_DISK_1: starting piece 1 at 02-OCT-25
channel ORA_DISK_1: finished piece 1 at 02-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_02/o1_mf_annnn_TAG20251002T191214_nfx09pkj_.bkp tag=TAG20251002T191214 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 02-OCT-25

Starting Control File and SPFILE Autobackup at 02-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_02/o1_mf_s_1213470735_nfx09r42_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 02-OCT-25

RMAN> 

TERMINAL 2 IN VMBOX1

[oracle@localhost ~]$ pwd
/home/oracle
[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ pwd
/u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ll
total 10400
-rw-rw----. 1 oracle oinstall     1544 Oct  2 19:03 hc_orcl.dat
-rw-rw----. 1 oracle oinstall     1544 Oct  2 16:36 hc_prod.dat
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall     1113 Oct  2 16:35 initorcl.ora
-rw-r--r--. 1 oracle oinstall     1094 Oct  2 16:33 initprod.ora
-rw-r-----. 1 oracle oinstall       24 Sep 30 21:07 lkORCL
-rw-r-----. 1 oracle oinstall       24 Oct  1 13:35 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Sep 30 21:09 orapworcl
-rw-r-----. 1 oracle oinstall     2048 Oct  1 13:37 orapwprod
-rw-r-----. 1 oracle oinstall 10600448 Oct  2 19:12 snapcf_orcl.f
-rw-r-----. 1 oracle oinstall     3584 Oct  2 19:03 spfileorcl.ora
-rw-r-----. 1 oracle oinstall     3584 Oct  2 16:31 spfileprod.ora
[oracle@localhost dbs]$ scp orapworcl oracle@192.168.31.77:/u01/app/oracle/product/19.0.0/dbhome_1/dbs
The authenticity of host '192.168.31.77 (192.168.31.77)' can't be established.
ECDSA key fingerprint is SHA256:scuFTIk3N36LKez0WolVxxqqmtcKBDrwMtFPqEP4sLM.
ECDSA key fingerprint is MD5:de:12:66:93:77:49:00:10:c8:cf:a6:88:cf:cd:b0:54.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '192.168.31.77' (ECDSA) to the list of known hosts.
oracle@192.168.31.77's password: 
orapworcl                                                                                                       100% 2048   145.1KB/s   00:00    
[oracle@localhost dbs]$ 


VMBOX 3 WHERE ORCL DATABASE IS ADDED AS CLONNED DATABASE;

TERMINAL 1

[oracle@vbox ~]$ cat /etc/oratab
#



# This file is used by ORACLE utilities.  It is created by root.sh
# and updated by either Database Configuration Assistant while creating
# a database or ASM Configuration Assistant while creating ASM instance.

# A colon, ':', is used as the field terminator.  A new line terminates
# the entry.  Lines beginning with a pound sign, '#', are comments.
#
# Entries are of the form:
#   $ORACLE_SID:$ORACLE_HOME:<N|Y>:
#
# The first and second fields are the system identifier and home
# directory of the database respectively.  The third field indicates
# to the dbstart utility that the database should , "Y", or should not,
# "N", be brought up at system boot time.
#
# Multiple entries with the same $ORACLE_SID are not allowed.
#


prod:/u01/app/oracle/product/19.0.0/dbhome_1:N
[oracle@vbox ~]$ pwd
/home/oracle
[oracle@vbox ~]$ cd //u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@vbox dbs]$ ll
total 10380
-rw-rw----. 1 oracle oinstall     1544 Sep 22 22:00 hc_prod.dat
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall       17 Oct  2 19:20 initorcl.ora
-rw-r--r--. 1 oracle oinstall     1094 Oct  2 18:14 initprod.ora
-rw-r-----. 1 oracle oinstall       24 Sep 22 21:50 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Oct  2 19:18 orapworcl
-rw-r-----. 1 oracle oinstall 10600448 Sep 22 22:01 snapcf_prod.f
-rw-r-----. 1 oracle oinstall     3584 Sep 22 21:50 spfileprod.ora
[oracle@vbox dbs]$ cat initprod.ora
prod.__data_transfer_cache_size=0
prod.__db_cache_size=570425344
prod.__inmemory_ext_roarea=0
prod.__inmemory_ext_rwarea=0
prod.__java_pool_size=16777216
prod.__large_pool_size=16777216
prod.__oracle_base='/u01/app/oracle'#ORACLE_BASE set from environment
prod.__pga_aggregate_target=620756992
prod.__sga_target=922746880
prod.__shared_io_pool_size=50331648
prod.__shared_pool_size=251658240
prod.__streams_pool_size=0
prod.__unified_pga_pool_size=0
*.audit_file_dest='/u01/app/oracle/admin/prod/adump'
*.audit_trail='db'
*.compatible='19.0.0'
*.control_files='/u01/app/oracle/oradata/PROD/control01.ctl','/u01/app/oracle/fast_recovery_area/PROD/control02.ctl'
*.db_block_size=8192
*.db_name='prod'
*.db_recovery_file_dest='/u01/app/oracle/fast_recovery_area'
*.db_recovery_file_dest_size=8256m
*.diagnostic_dest='/u01/app/oracle'
*.dispatchers='(PROTOCOL=TCP) (SERVICE=prodXDB)'
*.log_archive_format='%t_%s_%r.dbf'
*.memory_target=1457m
*.nls_language='AMERICAN'
*.nls_territory='AMERICA'
*.open_cursors=300
*.processes=300
*.remote_login_passwordfile='EXCLUSIVE'
*.undo_tablespace='UNDOTBS1'
[oracle@vbox dbs]$ mkdir -p /u01/app/oracle/admin/orcl/adump /u01/app/oracle/oradata/orcl /u01/app/oracle/fast_recovery_area/orcl
[oracle@vbox dbs]$ 

TERMIANL 2 IN VMBOX3

[oracle@vbox ~]$ pwd
/home/oracle
[oracle@vbox ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@vbox dbs]$ pwd
/u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@vbox dbs]$ ll
total 10372
-rw-rw----. 1 oracle oinstall     1544 Sep 22 22:00 hc_prod.dat
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall     1094 Oct  2 18:14 initprod.ora
-rw-r-----. 1 oracle oinstall       24 Sep 22 21:50 lkPROD
-rw-r-----. 1 oracle oinstall 10600448 Sep 22 22:01 snapcf_prod.f
-rw-r-----. 1 oracle oinstall     3584 Sep 22 21:50 spfileprod.ora
[oracle@vbox dbs]$ ls -ltr
total 10376
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oinstall       24 Sep 22 21:50 lkPROD
-rw-r-----. 1 oracle oinstall     3584 Sep 22 21:50 spfileprod.ora
-rw-rw----. 1 oracle oinstall     1544 Sep 22 22:00 hc_prod.dat
-rw-r-----. 1 oracle oinstall 10600448 Sep 22 22:01 snapcf_prod.f
-rw-r--r--. 1 oracle oinstall     1094 Oct  2 18:14 initprod.ora
-rw-r-----. 1 oracle oinstall     2048 Oct  2 19:18 orapworcl
[oracle@vbox dbs]$ vi initorcl.ora
[oracle@vbox dbs]$ ls -ltr
total 10380
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oinstall       24 Sep 22 21:50 lkPROD
-rw-r-----. 1 oracle oinstall     3584 Sep 22 21:50 spfileprod.ora
-rw-rw----. 1 oracle oinstall     1544 Sep 22 22:00 hc_prod.dat
-rw-r-----. 1 oracle oinstall 10600448 Sep 22 22:01 snapcf_prod.f
-rw-r--r--. 1 oracle oinstall     1094 Oct  2 18:14 initprod.ora
-rw-r-----. 1 oracle oinstall     2048 Oct  2 19:18 orapworcl
-rw-r--r--. 1 oracle oinstall       17 Oct  2 19:20 initorcl.ora
[oracle@vbox dbs]$ vi /etc/oratab
[oracle@vbox dbs]$ . oraenv
ORACLE_SID = [oracle] ? orcl
The Oracle base has been set to /u01/app/oracle
[oracle@vbox dbs]$ netmgr
[oracle@vbox dbs]$ tnsping orcl

TNS Ping Utility for Linux: Version 19.0.0.0.0 - Production on 02-OCT-2025 19:25:43

Copyright (c) 1997, 2019, Oracle.  All rights reserved.

Used parameter files:


Used TNSNAMES adapter to resolve the alias
Attempting to contact (DESCRIPTION = (ADDRESS_LIST = (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.31.98)(PORT = 1522))) (CONNECT_DATA = (SERVICE_NAME = orcl)))
OK (30 msec)
[oracle@vbox dbs]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Oct 2 19:26:12 2025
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
[oracle@vbox dbs]$ rman target sys/oracle@orcl

Recovery Manager: Release 19.0.0.0.0 - Production on Thu Oct 2 19:30:58 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: ORCL (DBID=1740999303)

RMAN> connect auxiliary sys/oracle

connected to auxiliary database: ORCL (not mounted)

RMAN>   RUN {
    DUPLICATE DATABASE TO orcl FROM ACTIVE DATABASE
    SPFILE
    PARAMETER_VALUE_CONVERT('orcl','orcl')
    SET DB_FILE_NAME_CONVERT='/u01/app/oracle/oradata/ORCL/','/u01/app/oracle/oradata/ORCL/'
    SET LOG_FILE_NAME_CONVERT='/u01/app/oracle/oradata/ORCL/','/u01/app/oracle/oradata/ORCL/'
    SET CONTROL_FILES='/u01/app/oracle/oradata/ORCL/control01.ctl','/u01/app/oracle/fast_recovery_area/ORCL/control02.ctl'
    SET DB_NAME ='orcl'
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
 '/u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileorcl.ora';
   sql clone "alter system set spfile= ''/u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileorcl.ora''";
}
executing Memory Script

Starting restore at 02-OCT-25
using channel ORA_AUX_DISK_1

channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: restoring SPFILE
output file name=/u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileorcl.ora
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
Finished restore at 02-OCT-25

sql statement: alter system set spfile= ''/u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileorcl.ora''

contents of Memory Script:
{
   sql clone "alter system set  db_name = 
 ''ORCL'' comment=
 ''duplicate'' scope=spfile";
   sql clone "alter system set  audit_file_dest = 
 ''/u01/app/oracle/admin/orcl/adump'' comment=
 '''' scope=spfile";
   sql clone "alter system set  dispatchers = 
 ''(PROTOCOL=TCP) (SERVICE=orclXDB)'' comment=
 '''' scope=spfile";
   sql clone "alter system set  db_file_name_convert = 
 ''/u01/app/oracle/oradata/ORCL/'', ''/u01/app/oracle/oradata/ORCL/'' comment=
 '''' scope=spfile";
   sql clone "alter system set  LOG_FILE_NAME_CONVERT = 
 ''/u01/app/oracle/oradata/ORCL/'', ''/u01/app/oracle/oradata/ORCL/'' comment=
 '''' scope=spfile";
   sql clone "alter system set  CONTROL_FILES = 
 ''/u01/app/oracle/oradata/ORCL/control01.ctl'', ''/u01/app/oracle/fast_recovery_area/ORCL/control02.ctl'' comment=
 '''' scope=spfile";
   sql clone "alter system set  db_name = 
 ''orcl'' comment=
 '''' scope=spfile";
   shutdown clone immediate;
   startup clone nomount;
}
executing Memory Script

sql statement: alter system set  db_name =  ''ORCL'' comment= ''duplicate'' scope=spfile

sql statement: alter system set  audit_file_dest =  ''/u01/app/oracle/admin/orcl/adump'' comment= '''' scope=spfile

sql statement: alter system set  dispatchers =  ''(PROTOCOL=TCP) (SERVICE=orclXDB)'' comment= '''' scope=spfile

sql statement: alter system set  db_file_name_convert =  ''/u01/app/oracle/oradata/ORCL/'', ''/u01/app/oracle/oradata/ORCL/'' comment= '''' scope=spfile

sql statement: alter system set  LOG_FILE_NAME_CONVERT =  ''/u01/app/oracle/oradata/ORCL/'', ''/u01/app/oracle/oradata/ORCL/'' comment= '''' scope=spfile

sql statement: alter system set  CONTROL_FILES =  ''/u01/app/oracle/oradata/ORCL/control01.ctl'', ''/u01/app/oracle/fast_recovery_area/ORCL/control02.ctl'' comment= '''' scope=spfile

sql statement: alter system set  db_name =  ''orcl'' comment= '''' scope=spfile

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
 ''orcl'' comment=
 ''Modified by RMAN duplicate'' scope=spfile";
   shutdown clone immediate;
   startup clone force nomount
   restore clone from service  'orcl' primary controlfile;
   alter clone database mount;
}
executing Memory Script

sql statement: alter system set  db_name =  ''ORCL'' comment= ''Modified by RMAN duplicate'' scope=spfile

sql statement: alter system set  db_unique_name =  ''orcl'' comment= ''Modified by RMAN duplicate'' scope=spfile

Oracle instance shut down

Oracle instance started

Total System Global Area    1140849904 bytes

Fixed Size                     8895728 bytes
Variable Size                301989888 bytes
Database Buffers             822083584 bytes
Redo Buffers                   7880704 bytes

Starting restore at 02-OCT-25
allocated channel: ORA_AUX_DISK_1
channel ORA_AUX_DISK_1: SID=35 device type=DISK

channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: restoring control file
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
output file name=/u01/app/oracle/oradata/ORCL/control01.ctl
output file name=/u01/app/oracle/fast_recovery_area/ORCL/control02.ctl
Finished restore at 02-OCT-25

database mounted
RMAN-05158: WARNING: auxiliary (logfile) file name /u01/app/oracle/oradata/ORCL/redo01.log conflicts with a file used by the target database
RMAN-05158: WARNING: auxiliary (logfile) file name /u01/app/oracle/oradata/ORCL/redo02.log conflicts with a file used by the target database
RMAN-05158: WARNING: auxiliary (logfile) file name /u01/app/oracle/oradata/ORCL/redo03.log conflicts with a file used by the target database
RMAN-05158: WARNING: auxiliary (datafile) file name /u01/app/oracle/oradata/ORCL/system01.dbf conflicts with a file used by the target database
RMAN-05158: WARNING: auxiliary (datafile) file name /u01/app/oracle/oradata/ORCL/sysaux01.dbf conflicts with a file used by the target database
RMAN-05158: WARNING: auxiliary (datafile) file name /u01/app/oracle/oradata/ORCL/undotbs01.dbf conflicts with a file used by the target database
RMAN-05158: WARNING: auxiliary (datafile) file name /u01/app/oracle/oradata/ORCL/users01.dbf conflicts with a file used by the target database
RMAN-05158: WARNING: auxiliary (tempfile) file name /u01/app/oracle/oradata/ORCL/temp01.dbf conflicts with a file used by the target database

contents of Memory Script:
{
   set newname for datafile  1 to 
 "/u01/app/oracle/oradata/ORCL/system01.dbf";
   set newname for datafile  3 to 
 "/u01/app/oracle/oradata/ORCL/sysaux01.dbf";
   set newname for datafile  4 to 
 "/u01/app/oracle/oradata/ORCL/undotbs01.dbf";
   set newname for datafile  7 to 
 "/u01/app/oracle/oradata/ORCL/users01.dbf";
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
channel ORA_AUX_DISK_1: restoring datafile 00001 to /u01/app/oracle/oradata/ORCL/system01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:26
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00003 to /u01/app/oracle/oradata/ORCL/sysaux01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:15
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00004 to /u01/app/oracle/oradata/ORCL/undotbs01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:15
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00007 to /u01/app/oracle/oradata/ORCL/users01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:02
Finished restore at 02-OCT-25

sql statement: alter system archive log current
current log archived

contents of Memory Script:
{
   restore clone force from service  'orcl' 
           archivelog from scn  2037743;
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
input datafile copy RECID=1 STAMP=1213472151 file name=/u01/app/oracle/oradata/ORCL/system01.dbf
datafile 3 switched to datafile copy
input datafile copy RECID=2 STAMP=1213472151 file name=/u01/app/oracle/oradata/ORCL/sysaux01.dbf
datafile 4 switched to datafile copy
input datafile copy RECID=3 STAMP=1213472151 file name=/u01/app/oracle/oradata/ORCL/undotbs01.dbf
datafile 7 switched to datafile copy
input datafile copy RECID=4 STAMP=1213472151 file name=/u01/app/oracle/oradata/ORCL/users01.dbf

contents of Memory Script:
{
   set until scn  2037953;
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

archived log for thread 1 with sequence 8 is already on disk as file /u01/app/oracle/fast_recovery_area/ORCL/archivelog/2025_10_02/o1_mf_1_8_nfx1owvf_.arc
archived log for thread 1 with sequence 9 is already on disk as file /u01/app/oracle/fast_recovery_area/ORCL/archivelog/2025_10_02/o1_mf_1_9_nfx1oxyl_.arc
archived log file name=/u01/app/oracle/fast_recovery_area/ORCL/archivelog/2025_10_02/o1_mf_1_8_nfx1owvf_.arc thread=1 sequence=8
archived log file name=/u01/app/oracle/fast_recovery_area/ORCL/archivelog/2025_10_02/o1_mf_1_9_nfx1oxyl_.arc thread=1 sequence=9
media recovery complete, elapsed time: 00:00:00
Finished recover at 02-OCT-25

contents of Memory Script:
{
   delete clone force archivelog all;
}
executing Memory Script

released channel: ORA_AUX_DISK_1
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=61 device type=DISK
deleted archived log
archived log file name=/u01/app/oracle/fast_recovery_area/ORCL/archivelog/2025_10_02/o1_mf_1_8_nfx1owvf_.arc RECID=1 STAMP=1213472148
deleted archived log
archived log file name=/u01/app/oracle/fast_recovery_area/ORCL/archivelog/2025_10_02/o1_mf_1_9_nfx1oxyl_.arc RECID=2 STAMP=1213472149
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
 ''ORCL'' comment=
 ''Reset to original value by RMAN'' scope=spfile";
   sql clone "alter system reset  db_unique_name scope=spfile";
}
executing Memory Script

sql statement: alter system set  db_name =  ''ORCL'' comment= ''Reset to original value by RMAN'' scope=spfile

sql statement: alter system reset  db_unique_name scope=spfile
Oracle instance started

Total System Global Area    1140849904 bytes

Fixed Size                     8895728 bytes
Variable Size                301989888 bytes
Database Buffers             822083584 bytes
Redo Buffers                   7880704 bytes
sql statement: CREATE CONTROLFILE REUSE SET DATABASE "ORCL" RESETLOGS ARCHIVELOG 
  MAXLOGFILES     16
  MAXLOGMEMBERS      3
  MAXDATAFILES      100
  MAXINSTANCES     8
  MAXLOGHISTORY      292
 LOGFILE
  GROUP     1 ( '/u01/app/oracle/oradata/ORCL/redo01.log' ) SIZE 200 M  REUSE,
  GROUP     2 ( '/u01/app/oracle/oradata/ORCL/redo02.log' ) SIZE 200 M  REUSE,
  GROUP     3 ( '/u01/app/oracle/oradata/ORCL/redo03.log' ) SIZE 200 M  REUSE
 DATAFILE
  '/u01/app/oracle/oradata/ORCL/system01.dbf'
 CHARACTER SET AL32UTF8


contents of Memory Script:
{
   set newname for tempfile  1 to 
 "/u01/app/oracle/oradata/ORCL/temp01.dbf";
   switch clone tempfile all;
   catalog clone datafilecopy  "/u01/app/oracle/oradata/ORCL/sysaux01.dbf", 
 "/u01/app/oracle/oradata/ORCL/undotbs01.dbf", 
 "/u01/app/oracle/oradata/ORCL/users01.dbf";
   switch clone datafile all;
}
executing Memory Script

executing command: SET NEWNAME

renamed tempfile 1 to /u01/app/oracle/oradata/ORCL/temp01.dbf in control file

cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/ORCL/sysaux01.dbf RECID=1 STAMP=1213472177
cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/ORCL/undotbs01.dbf RECID=2 STAMP=1213472177
cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/ORCL/users01.dbf RECID=3 STAMP=1213472177

datafile 3 switched to datafile copy
input datafile copy RECID=1 STAMP=1213472177 file name=/u01/app/oracle/oradata/ORCL/sysaux01.dbf
datafile 4 switched to datafile copy
input datafile copy RECID=2 STAMP=1213472177 file name=/u01/app/oracle/oradata/ORCL/undotbs01.dbf
datafile 7 switched to datafile copy
input datafile copy RECID=3 STAMP=1213472177 file name=/u01/app/oracle/oradata/ORCL/users01.dbf

contents of Memory Script:
{
   Alter clone database open resetlogs;
}
executing Memory Script

database opened
Finished Duplicate Db at 02-OCT-25

RMAN> 

CLONNING OF DATABASE ORCL COMPLETED IN VMBOX 3













