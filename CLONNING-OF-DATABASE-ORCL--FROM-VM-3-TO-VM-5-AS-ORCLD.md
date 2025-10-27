_**CLONNING OF DATABASE ORCL  FROM VM 3 TO VM 5 AS ORCLD**_

_**TERMINAL 1 IN VM 3:**_

login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.77                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Mon Oct 27 11:31:09 2025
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

# "N", be brought up at system boot time.
#
# Multiple entries with the same $ORACLE_SID are not allowed.
#


prod:/u01/app/oracle/product/19.0.0/dbhome_1:N
MYDB:/u01/app/oracle/product/19.0.0/dbhome_1:N


orcl:/u01/app/oracle/product/19.0.0/dbhome_1:N
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? orcl
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Mon Oct 27 11:52:28 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> !
[oracle@localhost ~]$ netmgr
[oracle@localhost ~]$ lsnrctl start listener

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 27-OCT-2025 11:54:22

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

TNS-01106: Listener using listener name listener has already been started
[oracle@localhost ~]$ rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Mon Oct 27 11:54:48 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: ORCL (DBID=1743332925)

RMAN> list backup;

using target database control file instead of recovery catalog
specification does not match any backup in the repository

RMAN> backup database plus archivelog;


Starting backup at 27-OCT-25
current log archived
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=108 device type=DISK
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=5 RECID=1 STAMP=1215602588
input archived log thread=1 sequence=6 RECID=2 STAMP=1215602637
input archived log thread=1 sequence=7 RECID=3 STAMP=1215604522
channel ORA_DISK_1: starting piece 1 at 27-OCT-25
channel ORA_DISK_1: finished piece 1 at 27-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_27/o1_mf_annnn_TAG20251027T115522_nhy42lpt_.bkp tag=TAG20251027T115522 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:07
Finished backup at 27-OCT-25

Starting backup at 27-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/ORCL/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/ORCL/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/ORCL/undotbs01.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/ORCL/users01.dbf
channel ORA_DISK_1: starting piece 1 at 27-OCT-25
channel ORA_DISK_1: finished piece 1 at 27-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_27/o1_mf_nnndf_TAG20251027T115529_nhy42syv_.bkp tag=TAG20251027T115529 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:45
Finished backup at 27-OCT-25

Starting backup at 27-OCT-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=8 RECID=4 STAMP=1215604575
channel ORA_DISK_1: starting piece 1 at 27-OCT-25
channel ORA_DISK_1: finished piece 1 at 27-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/backupset/2025_10_27/o1_mf_annnn_TAG20251027T115615_nhy4479f_.bkp tag=TAG20251027T115615 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 27-OCT-25

Starting Control File and SPFILE Autobackup at 27-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/ORCL/autobackup/2025_10_27/o1_mf_s_1215604576_nhy448vv_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 27-OCT-25


_**TERMINAL 2 IN VM 3:**_

login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.77                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Mon Oct 27 11:51:55 2025 from anirbanbasak.lan
[oracle@localhost ~]$ pwd
/home/oracle
[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs/
[oracle@localhost dbs]$ ll
total 20768
-rw-r--r--. 1 oracle oinstall     1136 Oct 13 01:04 create_mydb.sql
-rw-rw----. 1 oracle oinstall     1544 Oct 13 01:29 hc_MYDB.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 27 11:20 hc_orcl.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 12 19:04 hc_prod.dat
-rw-r--r--. 1 oracle oinstall     1447 Oct 13 00:59 initMYDB.ora
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall     1094 Oct 26 21:32 initorcl.ora
-rw-r--r--. 1 oracle oinstall     1094 Oct  2 18:14 initprod.ora
-rw-r-----. 1 oracle oinstall       24 Oct 13 01:04 lkMYDB
-rw-r-----. 1 oracle oinstall       24 Oct 26 21:21 lkORCL
-rw-r-----. 1 oracle oinstall       24 Sep 22 21:50 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Oct 26 21:23 orapworcl
-rw-r-----. 1 oracle oinstall     2048 Oct 27 11:26 orapworcld
-rw-r-----. 1 oracle oinstall 10600448 Oct 27 11:56 snapcf_orcl.f
-rw-r-----. 1 oracle oinstall 10600448 Oct 12 12:43 snapcf_prod.f
-rw-r-----. 1 oracle oinstall     3584 Oct 13 01:29 spfileMYDB.ora
-rw-r-----. 1 oracle oinstall     3584 Oct 27 11:20 spfileorcl.ora
-rw-r-----. 1 oracle oinstall     3584 Oct 12 12:23 spfileprod.ora
[oracle@localhost dbs]$ scp orapworcld oracle@192.168.31.36:/u01/app/oracle/product/19.0.0/dbhome_1/dbs
The authenticity of host '192.168.31.36 (192.168.31.36)' can't be established.
ECDSA key fingerprint is SHA256:IfdTx58KIqrAitLHrpCHgNQYwwH3AFCrLkZXQJd6YSM.
ECDSA key fingerprint is MD5:28:9d:85:30:46:3b:32:c8:04:b5:d1:11:7d:6d:31:cf.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '192.168.31.36' (ECDSA) to the list of known hosts.
oracle@192.168.31.36's password:
orapworcld                                                                                              100% 2048   125.4KB/s   00:00
[oracle@localhost dbs]$


_**TERMINAL 1 IN VM 5**_

login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.36                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Mon Oct 27 11:18:52 2025 from anirbanbasak.lan
[oracle@localhost ~]$ pwd
/home/oracle
[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ll
total 68
-rw-r--r--. 1 oracle oinstall 1137 Oct 12 20:46 create_mydb.sql
-rw-rw----. 1 oracle oinstall 1544 Oct 12 21:26 hc_MYDB.dat
-rw-rw----. 1 oracle oinstall 1544 Oct 23 19:17 hc_orcl.dat
-rw-rw----. 1 oracle oinstall 1544 Oct 26 20:43 hc_prod.dat
-rw-r--r--. 1 oracle oinstall 1467 Oct 12 20:41 initMYDB.ora
-rwxr-xr-x. 1 oracle oinstall 3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall   17 Oct 27 11:59 initorcld.ora
-rw-r--r--. 1 oracle oinstall 1094 Oct 11 02:21 initorcl.ora
-rw-r--r--. 1 oracle oinstall 1094 Oct 26 20:43 initprod.ora
-rw-r-----. 1 oracle oinstall   24 Oct 12 20:09 lkMYDB
-rw-r-----. 1 oracle oinstall   24 Oct 25 22:03 lkPROD
-rw-r-----. 1 oracle oinstall 2048 Oct 11 01:58 orapworcl
-rw-r-----. 1 oracle oinstall 2048 Oct 27 11:57 orapworcld
-rw-r-----. 1 oracle oinstall 2048 Oct 25 22:05 orapwprod
-rw-r-----. 1 oracle oinstall 2560 Oct 12 21:21 spfileMYDB.ora
-rw-r-----. 1 oracle oinstall 3584 Oct 23 22:01 spfileorcl.ora
-rw-r-----. 1 oracle oinstall 3584 Oct 26 20:43 spfileprod.ora
[oracle@localhost dbs]$ cat initorcl.ora
orcl.__data_transfer_cache_size=0
orcl.__db_cache_size=570425344
orcl.__inmemory_ext_roarea=0
orcl.__inmemory_ext_rwarea=0
orcl.__java_pool_size=16777216
orcl.__large_pool_size=16777216
orcl.__oracle_base='/u01/app/oracle'#ORACLE_BASE set from environment
orcl.__pga_aggregate_target=620756992
orcl.__sga_target=922746880
orcl.__shared_io_pool_size=50331648
orcl.__shared_pool_size=251658240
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
*.memory_target=1457m
*.nls_language='AMERICAN'
*.nls_territory='AMERICA'
*.open_cursors=300
*.processes=300
*.remote_login_passwordfile='EXCLUSIVE'
*.undo_tablespace='UNDOTBS1'
[oracle@localhost dbs]$ mkdir -p /u01/app/oracle/admin/orcld/adump /u01/app/oracle/oradata/ORCLD /u01/app/oracle/fast_recovery_area/ORCLD
[oracle@localhost dbs]$


_**TERMINAL 2 IN VM 5**_

login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.36                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Mon Oct 27 11:17:09 2025
[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ll
total 60
-rw-r--r--. 1 oracle oinstall 1137 Oct 12 20:46 create_mydb.sql
-rw-rw----. 1 oracle oinstall 1544 Oct 12 21:26 hc_MYDB.dat
-rw-rw----. 1 oracle oinstall 1544 Oct 23 19:17 hc_orcl.dat
-rw-rw----. 1 oracle oinstall 1544 Oct 26 20:43 hc_prod.dat
-rw-r--r--. 1 oracle oinstall 1467 Oct 12 20:41 initMYDB.ora
-rwxr-xr-x. 1 oracle oinstall 3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall 1094 Oct 11 02:21 initorcl.ora
-rw-r--r--. 1 oracle oinstall 1094 Oct 26 20:43 initprod.ora
-rw-r-----. 1 oracle oinstall   24 Oct 12 20:09 lkMYDB
-rw-r-----. 1 oracle oinstall   24 Oct 25 22:03 lkPROD
-rw-r-----. 1 oracle oinstall 2048 Oct 11 01:58 orapworcl
-rw-r-----. 1 oracle oinstall 2048 Oct 25 22:05 orapwprod
-rw-r-----. 1 oracle oinstall 2560 Oct 12 21:21 spfileMYDB.ora
-rw-r-----. 1 oracle oinstall 3584 Oct 23 22:01 spfileorcl.ora
-rw-r-----. 1 oracle oinstall 3584 Oct 26 20:43 spfileprod.ora
[oracle@localhost dbs]$ ls -ltr
total 60
-rwxr-xr-x. 1 oracle oinstall 3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oinstall 2048 Oct 11 01:58 orapworcl
-rw-r--r--. 1 oracle oinstall 1094 Oct 11 02:21 initorcl.ora
-rw-r-----. 1 oracle oinstall   24 Oct 12 20:09 lkMYDB
-rw-r--r--. 1 oracle oinstall 1467 Oct 12 20:41 initMYDB.ora
-rw-r--r--. 1 oracle oinstall 1137 Oct 12 20:46 create_mydb.sql
-rw-r-----. 1 oracle oinstall 2560 Oct 12 21:21 spfileMYDB.ora
-rw-rw----. 1 oracle oinstall 1544 Oct 12 21:26 hc_MYDB.dat
-rw-rw----. 1 oracle oinstall 1544 Oct 23 19:17 hc_orcl.dat
-rw-r-----. 1 oracle oinstall 3584 Oct 23 22:01 spfileorcl.ora
-rw-r-----. 1 oracle oinstall   24 Oct 25 22:03 lkPROD
-rw-r-----. 1 oracle oinstall 2048 Oct 25 22:05 orapwprod
-rw-rw----. 1 oracle oinstall 1544 Oct 26 20:43 hc_prod.dat
-rw-r-----. 1 oracle oinstall 3584 Oct 26 20:43 spfileprod.ora
-rw-r--r--. 1 oracle oinstall 1094 Oct 26 20:43 initprod.ora
[oracle@localhost dbs]$ ls -ltr
total 64
-rwxr-xr-x. 1 oracle oinstall 3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oinstall 2048 Oct 11 01:58 orapworcl
-rw-r--r--. 1 oracle oinstall 1094 Oct 11 02:21 initorcl.ora
-rw-r-----. 1 oracle oinstall   24 Oct 12 20:09 lkMYDB
-rw-r--r--. 1 oracle oinstall 1467 Oct 12 20:41 initMYDB.ora
-rw-r--r--. 1 oracle oinstall 1137 Oct 12 20:46 create_mydb.sql
-rw-r-----. 1 oracle oinstall 2560 Oct 12 21:21 spfileMYDB.ora
-rw-rw----. 1 oracle oinstall 1544 Oct 12 21:26 hc_MYDB.dat
-rw-rw----. 1 oracle oinstall 1544 Oct 23 19:17 hc_orcl.dat
-rw-r-----. 1 oracle oinstall 3584 Oct 23 22:01 spfileorcl.ora
-rw-r-----. 1 oracle oinstall   24 Oct 25 22:03 lkPROD
-rw-r-----. 1 oracle oinstall 2048 Oct 25 22:05 orapwprod
-rw-rw----. 1 oracle oinstall 1544 Oct 26 20:43 hc_prod.dat
-rw-r-----. 1 oracle oinstall 3584 Oct 26 20:43 spfileprod.ora
-rw-r--r--. 1 oracle oinstall 1094 Oct 26 20:43 initprod.ora
-rw-r-----. 1 oracle oinstall 2048 Oct 27 11:57 orapworcld
[oracle@localhost dbs]$ vi initorcld.ora
[oracle@localhost dbs]$ ls -ltr
total 68
-rwxr-xr-x. 1 oracle oinstall 3079 May 14  2015 init.ora
-rw-r-----. 1 oracle oinstall 2048 Oct 11 01:58 orapworcl
-rw-r--r--. 1 oracle oinstall 1094 Oct 11 02:21 initorcl.ora
-rw-r-----. 1 oracle oinstall   24 Oct 12 20:09 lkMYDB
-rw-r--r--. 1 oracle oinstall 1467 Oct 12 20:41 initMYDB.ora
-rw-r--r--. 1 oracle oinstall 1137 Oct 12 20:46 create_mydb.sql
-rw-r-----. 1 oracle oinstall 2560 Oct 12 21:21 spfileMYDB.ora
-rw-rw----. 1 oracle oinstall 1544 Oct 12 21:26 hc_MYDB.dat
-rw-rw----. 1 oracle oinstall 1544 Oct 23 19:17 hc_orcl.dat
-rw-r-----. 1 oracle oinstall 3584 Oct 23 22:01 spfileorcl.ora
-rw-r-----. 1 oracle oinstall   24 Oct 25 22:03 lkPROD
-rw-r-----. 1 oracle oinstall 2048 Oct 25 22:05 orapwprod
-rw-rw----. 1 oracle oinstall 1544 Oct 26 20:43 hc_prod.dat
-rw-r-----. 1 oracle oinstall 3584 Oct 26 20:43 spfileprod.ora
-rw-r--r--. 1 oracle oinstall 1094 Oct 26 20:43 initprod.ora
-rw-r-----. 1 oracle oinstall 2048 Oct 27 11:57 orapworcld
-rw-r--r--. 1 oracle oinstall   17 Oct 27 11:59 initorcld.ora
[oracle@localhost dbs]$ vi /etc/oratab
[oracle@localhost dbs]$ . oraenv
ORACLE_SID = [oracle] ? orcld
The Oracle base has been set to /u01/app/oracle
[oracle@localhost dbs]$ netmgr
[oracle@localhost dbs]$ tnsping orcl

TNS Ping Utility for Linux: Version 19.0.0.0.0 - Production on 27-OCT-2025 12:01:49

Copyright (c) 1997, 2019, Oracle.  All rights reserved.

Used parameter files:


Used TNSNAMES adapter to resolve the alias
Attempting to contact (DESCRIPTION = (ADDRESS_LIST = (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.31.77)(PORT =              1521))) (CONNECT_DATA = (SERVICE_NAME = orcl)))
OK (20 msec)
[oracle@localhost dbs]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Mon Oct 27 12:02:07 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup nomount;
ORACLE instance started.

Total System Global Area  243268216 bytes
Fixed Size                  8895096 bytes
Variable Size             180355072 bytes
Database Buffers           50331648 bytes
Redo Buffers                3686400 bytes
SQL> !rman target sys/oracle@orcl

Recovery Manager: Release 19.0.0.0.0 - Production on Mon Oct 27 12:04:58 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: ORCL (DBID=1743332925)

RMAN> connect auxiliary sys/oracle

connected to auxiliary database: ORCL (not mounted)

RMAN>     RUN {
    DUPLICATE DATABASE TO orcld FROM ACTIVE DATABASE
2> 3>     SPFILE
    PARAMETER_VALUE_CONVERT('orcl','orcld')
    SET DB_FILE_NAME_CONVERT='/u01/app/oracle/oradata/ORCL/','/u01/app/oracle/oradata/ORCLD/'
    SET LOG_FILE_NAME_CONVERT='/u01/app/oracle/oradata/ORCL/','/u01/app/oracle/oradata/ORCLD/'
    SET CONTROL_FILES='/u01/app/oracle/oradata/ORCLD/control01.ctl','/u01/app/oracle/fast_recovery_area/ORCLD/control02.ctl'
    SET DB_NAME ='orcld'
    NOFILENAMECHECK;
}4> 5> 6> 7> 8> 9> 10>

Starting Duplicate Db at 27-OCT-25
using target database control file instead of recovery catalog
allocated channel: ORA_AUX_DISK_1
channel ORA_AUX_DISK_1: SID=39 device type=DISK
current log archived

contents of Memory Script:
{
   restore clone from service  'orcl' spfile to
 '/u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileorcld.ora';
   sql clone "alter system set spfile= ''/u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileorcld.ora''";
}
executing Memory Script

Starting restore at 27-OCT-25
using channel ORA_AUX_DISK_1

channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: restoring SPFILE
output file name=/u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileorcld.ora
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
Finished restore at 27-OCT-25

sql statement: alter system set spfile= ''/u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileorcld.ora''

contents of Memory Script:
{
   sql clone "alter system set  db_name =
 ''ORCLD'' comment=
 ''duplicate'' scope=spfile";
   sql clone "alter system set  audit_file_dest =
 ''/u01/app/oracle/admin/orcld/adump'' comment=
 '''' scope=spfile";
   sql clone "alter system set  dispatchers =
 ''(PROTOCOL=TCP) (SERVICE=orcldXDB)'' comment=
 '''' scope=spfile";
   sql clone "alter system set  db_file_name_convert =
 ''/u01/app/oracle/oradata/ORCL/'', ''/u01/app/oracle/oradata/ORCLD/'' comment=
 '''' scope=spfile";
   sql clone "alter system set  LOG_FILE_NAME_CONVERT =
 ''/u01/app/oracle/oradata/ORCL/'', ''/u01/app/oracle/oradata/ORCLD/'' comment=
 '''' scope=spfile";
   sql clone "alter system set  CONTROL_FILES =
 ''/u01/app/oracle/oradata/ORCLD/control01.ctl'', ''/u01/app/oracle/fast_recovery_area/ORCLD/control02.ctl'' comment=
 '''' scope=spfile";
   sql clone "alter system set  db_name =
 ''orcld'' comment=
 '''' scope=spfile";
   shutdown clone immediate;
   startup clone nomount;
}
executing Memory Script

sql statement: alter system set  db_name =  ''ORCLD'' comment= ''duplicate'' scope=spfile

sql statement: alter system set  audit_file_dest =  ''/u01/app/oracle/admin/orcld/adump'' comment= '''' scope=spfile

sql statement: alter system set  dispatchers =  ''(PROTOCOL=TCP) (SERVICE=orcldXDB)'' comment= '''' scope=spfile

sql statement: alter system set  db_file_name_convert =  ''/u01/app/oracle/oradata/ORCL/'', ''/u01/app/oracle/oradata/ORCLD/'' comment= '''' scope=spfile

sql statement: alter system set  LOG_FILE_NAME_CONVERT =  ''/u01/app/oracle/oradata/ORCL/'', ''/u01/app/oracle/oradata/ORCLD/'' comment= '''' scope=spfile

sql statement: alter system set  CONTROL_FILES =  ''/u01/app/oracle/oradata/ORCLD/control01.ctl'', ''/u01/app/oracle/fast_recovery_area/ORCLD/control02.ctl'' comment= '''' scope=spfile

sql statement: alter system set  db_name =  ''orcld'' comment= '''' scope=spfile

Oracle instance shut down

connected to auxiliary database (not started)
Oracle instance started

Total System Global Area    1526722880 bytes

Fixed Size                     8896832 bytes
Variable Size                889192448 bytes
Database Buffers             620756992 bytes
Redo Buffers                   7876608 bytes

contents of Memory Script:
{
   sql clone "alter system set  db_name =
 ''ORCL'' comment=
 ''Modified by RMAN duplicate'' scope=spfile";
   sql clone "alter system set  db_unique_name =
 ''orcld'' comment=
 ''Modified by RMAN duplicate'' scope=spfile";
   shutdown clone immediate;
   startup clone force nomount
   restore clone from service  'orcl' primary controlfile;
   alter clone database mount;
}
executing Memory Script

sql statement: alter system set  db_name =  ''ORCL'' comment= ''Modified by RMAN duplicate'' scope=spfile

sql statement: alter system set  db_unique_name =  ''orcld'' comment= ''Modified by RMAN duplicate'' scope=spfile

Oracle instance shut down

Oracle instance started

Total System Global Area    1526722880 bytes

Fixed Size                     8896832 bytes
Variable Size                889192448 bytes
Database Buffers             620756992 bytes
Redo Buffers                   7876608 bytes

Starting restore at 27-OCT-25
allocated channel: ORA_AUX_DISK_1
channel ORA_AUX_DISK_1: SID=34 device type=DISK

channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: restoring control file
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
output file name=/u01/app/oracle/oradata/ORCLD/control01.ctl
output file name=/u01/app/oracle/fast_recovery_area/ORCLD/control02.ctl
Finished restore at 27-OCT-25

database mounted

contents of Memory Script:
{
   set newname for datafile  1 to
 "/u01/app/oracle/oradata/ORCLD/system01.dbf";
   set newname for datafile  3 to
 "/u01/app/oracle/oradata/ORCLD/sysaux01.dbf";
   set newname for datafile  4 to
 "/u01/app/oracle/oradata/ORCLD/undotbs01.dbf";
   set newname for datafile  7 to
 "/u01/app/oracle/oradata/ORCLD/users01.dbf";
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

Starting restore at 27-OCT-25
using channel ORA_AUX_DISK_1

channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00001 to /u01/app/oracle/oradata/ORCLD/system01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:25
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00003 to /u01/app/oracle/oradata/ORCLD/sysaux01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:15
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00004 to /u01/app/oracle/oradata/ORCLD/undotbs01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:15
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00007 to /u01/app/oracle/oradata/ORCLD/users01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
Finished restore at 27-OCT-25

sql statement: alter system archive log current
current log archived

contents of Memory Script:
{
   restore clone force from service  'orcl'
           archivelog from scn  2038624;
   switch clone datafile all;
}
executing Memory Script

Starting restore at 27-OCT-25
using channel ORA_AUX_DISK_1

channel ORA_AUX_DISK_1: starting archived log restore to default destination
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: restoring archived log
archived log thread=1 sequence=10
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
channel ORA_AUX_DISK_1: starting archived log restore to default destination
channel ORA_AUX_DISK_1: using network backup set from service orcl
channel ORA_AUX_DISK_1: restoring archived log
archived log thread=1 sequence=11
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
Finished restore at 27-OCT-25

datafile 1 switched to datafile copy
input datafile copy RECID=5 STAMP=1215605463 file name=/u01/app/oracle/oradata/ORCLD/system01.dbf
datafile 3 switched to datafile copy
input datafile copy RECID=6 STAMP=1215605463 file name=/u01/app/oracle/oradata/ORCLD/sysaux01.dbf
datafile 4 switched to datafile copy
input datafile copy RECID=7 STAMP=1215605463 file name=/u01/app/oracle/oradata/ORCLD/undotbs01.dbf
datafile 7 switched to datafile copy
input datafile copy RECID=8 STAMP=1215605463 file name=/u01/app/oracle/oradata/ORCLD/users01.dbf

contents of Memory Script:
{
   set until scn  2038789;
   recover
   clone database
    delete archivelog
   ;
}
executing Memory Script

executing command: SET until clause

Starting recover at 27-OCT-25
using channel ORA_AUX_DISK_1

starting media recovery

archived log for thread 1 with sequence 10 is already on disk as file /u01/app/oracle/fast_recovery_area/ORCLD/archivelog/2025_10_27/o1_mf_1_10_nhy4zwwh_.arc
archived log for thread 1 with sequence 11 is already on disk as file /u01/app/oracle/fast_recovery_area/ORCLD/archivelog/2025_10_27/o1_mf_1_11_nhy4zxws_.arc
archived log file name=/u01/app/oracle/fast_recovery_area/ORCLD/archivelog/2025_10_27/o1_mf_1_10_nhy4zwwh_.arc thread=1 sequence=10
archived log file name=/u01/app/oracle/fast_recovery_area/ORCLD/archivelog/2025_10_27/o1_mf_1_11_nhy4zxws_.arc thread=1 sequence=11
media recovery complete, elapsed time: 00:00:00
Finished recover at 27-OCT-25

contents of Memory Script:
{
   delete clone force archivelog all;
}
executing Memory Script

released channel: ORA_AUX_DISK_1
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=57 device type=DISK
deleted archived log
archived log file name=/u01/app/oracle/fast_recovery_area/ORCLD/archivelog/2025_10_27/o1_mf_1_10_nhy4zwwh_.arc RECID=1 STAMP=1215605460
deleted archived log
archived log file name=/u01/app/oracle/fast_recovery_area/ORCLD/archivelog/2025_10_27/o1_mf_1_11_nhy4zxws_.arc RECID=2 STAMP=1215605461
Deleted 2 objects

Oracle instance started

Total System Global Area    1526722880 bytes

Fixed Size                     8896832 bytes
Variable Size                889192448 bytes
Database Buffers             620756992 bytes
Redo Buffers                   7876608 bytes

contents of Memory Script:
{
   sql clone "alter system set  db_name =
 ''ORCLD'' comment=
 ''Reset to original value by RMAN'' scope=spfile";
   sql clone "alter system reset  db_unique_name scope=spfile";
}
executing Memory Script

sql statement: alter system set  db_name =  ''ORCLD'' comment= ''Reset to original value by RMAN'' scope=spfile

sql statement: alter system reset  db_unique_name scope=spfile
Oracle instance started

Total System Global Area    1526722880 bytes

Fixed Size                     8896832 bytes
Variable Size                889192448 bytes
Database Buffers             620756992 bytes
Redo Buffers                   7876608 bytes
sql statement: CREATE CONTROLFILE REUSE SET DATABASE "ORCLD" RESETLOGS ARCHIVELOG
  MAXLOGFILES     16
  MAXLOGMEMBERS      3
  MAXDATAFILES      100
  MAXINSTANCES     8
  MAXLOGHISTORY      292
 LOGFILE
  GROUP     1 ( '/u01/app/oracle/oradata/ORCLD/redo01.log' ) SIZE 200 M  REUSE,
  GROUP     2 ( '/u01/app/oracle/oradata/ORCLD/redo02.log' ) SIZE 200 M  REUSE,
  GROUP     3 ( '/u01/app/oracle/oradata/ORCLD/redo03.log' ) SIZE 200 M  REUSE
 DATAFILE
  '/u01/app/oracle/oradata/ORCLD/system01.dbf'
 CHARACTER SET AL32UTF8


contents of Memory Script:
{
   set newname for tempfile  1 to
 "/u01/app/oracle/oradata/ORCLD/temp01.dbf";
   switch clone tempfile all;
   catalog clone datafilecopy  "/u01/app/oracle/oradata/ORCLD/sysaux01.dbf",
 "/u01/app/oracle/oradata/ORCLD/undotbs01.dbf",
 "/u01/app/oracle/oradata/ORCLD/users01.dbf";
   switch clone datafile all;
}
executing Memory Script

executing command: SET NEWNAME

renamed tempfile 1 to /u01/app/oracle/oradata/ORCLD/temp01.dbf in control file

cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/ORCLD/sysaux01.dbf RECID=1 STAMP=1215605490
cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/ORCLD/undotbs01.dbf RECID=2 STAMP=1215605490
cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/ORCLD/users01.dbf RECID=3 STAMP=1215605490

datafile 3 switched to datafile copy
input datafile copy RECID=1 STAMP=1215605490 file name=/u01/app/oracle/oradata/ORCLD/sysaux01.dbf
datafile 4 switched to datafile copy
input datafile copy RECID=2 STAMP=1215605490 file name=/u01/app/oracle/oradata/ORCLD/undotbs01.dbf
datafile 7 switched to datafile copy
input datafile copy RECID=3 STAMP=1215605490 file name=/u01/app/oracle/oradata/ORCLD/users01.dbf

contents of Memory Script:
{
   Alter clone database open resetlogs;
}
executing Memory Script

database opened
Finished Duplicate Db at 27-OCT-25

_**DATABASE CLONNING OF ORCL SUCCESSFUL AS ORCLD**_

