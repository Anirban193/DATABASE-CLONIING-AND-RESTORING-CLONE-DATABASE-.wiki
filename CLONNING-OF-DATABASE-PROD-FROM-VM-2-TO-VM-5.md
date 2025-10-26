CLONNING OF DATABASE PROD FROM VM 2 TO VM5 

login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.105                               │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Sun Oct 26 20:04:27 2025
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
prod:/u01/app/oracle/product/19.0.0/dbhome_1:N
orcl:/u01/app/oracle/product/19.0.0/dbhome_1:N
ORCLDB:/u01/app/oracle/product/19.0.0/dbhome_1:N





[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sun Oct 26 20:07:17 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size                  8896880 bytes
Variable Size             956301312 bytes
Database Buffers          570425344 bytes
Redo Buffers                7876608 bytes
Database mounted.
Database opened.
SQL> !netmgr

SQL> !lsnrctl start listener

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 26-OCT-2025 20:11:48

Copyright (c) 1991, 2019, Oracle.  All rights reserved.



Starting /u01/app/oracle/product/19.0.0/dbhome_1/bin/tnslsnr: please wait...

TNSLSNR for Linux: Version 19.0.0.0.0 - Production
System parameter file is /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Log messages written to /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Error listening on: (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=191.168.31.105)(PORT=1521)))
TNS-12545: Connect failed because target host or object does not exist
 TNS-12560: TNS:protocol adapter error
  TNS-00515: Connect failed because target host or object does not exist
   Linux Error: 99: Cannot assign requested address

Listener failed to start. See the error message(s) above...


SQL> SQL> SQL>
SQL> !
[oracle@localhost ~]$ netmgr
[oracle@localhost ~]$ lsnrctl start listener

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 26-OCT-2025 20:15:54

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
Start Date                26-OCT-2025 20:15:54
Uptime                    0 days 0 hr. 0 min. 0 sec
Trace Level               off
Security                  ON: Local OS Authentication
SNMP                      OFF
Listener Parameter File   /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Listener Log File         /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Listening Endpoints Summary...
  (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=192.168.31.105)(PORT=1521)))
Services Summary...
Service "prod" has 1 instance(s).
  Instance "prod", status UNKNOWN, has 1 handler(s) for this service...
The command completed successfully
[oracle@localhost ~]$ rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Sun Oct 26 20:16:18 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=624012031)

RMAN> list backup;

using target database control file instead of recovery catalog
specification does not match any backup in the repository

RMAN> backup database plus archivelog;


Starting backup at 26-OCT-25
current log archived
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=107 device type=DISK
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=5 RECID=1 STAMP=1212174438
input archived log thread=1 sequence=6 RECID=2 STAMP=1212499903
input archived log thread=1 sequence=7 RECID=3 STAMP=1212620822
input archived log thread=1 sequence=8 RECID=4 STAMP=1213362764
input archived log thread=1 sequence=9 RECID=5 STAMP=1213468080
input archived log thread=1 sequence=10 RECID=6 STAMP=1213468263
input archived log thread=1 sequence=11 RECID=7 STAMP=1213469330
input archived log thread=1 sequence=12 RECID=8 STAMP=1213985280
input archived log thread=1 sequence=13 RECID=9 STAMP=1213986621
input archived log thread=1 sequence=14 RECID=10 STAMP=1213986662
input archived log thread=1 sequence=15 RECID=11 STAMP=1213988845
input archived log thread=1 sequence=16 RECID=12 STAMP=1213999211
input archived log thread=1 sequence=17 RECID=13 STAMP=1214004616
input archived log thread=1 sequence=18 RECID=14 STAMP=1214004688
input archived log thread=1 sequence=19 RECID=15 STAMP=1214044576
input archived log thread=1 sequence=20 RECID=16 STAMP=1214044762
input archived log thread=1 sequence=21 RECID=17 STAMP=1214044844
input archived log thread=1 sequence=22 RECID=18 STAMP=1214047349
input archived log thread=1 sequence=23 RECID=19 STAMP=1214047625
input archived log thread=1 sequence=24 RECID=20 STAMP=1214047676
input archived log thread=1 sequence=25 RECID=21 STAMP=1214219554
input archived log thread=1 sequence=26 RECID=22 STAMP=1214523746
input archived log thread=1 sequence=27 RECID=23 STAMP=1214524398
input archived log thread=1 sequence=28 RECID=24 STAMP=1214524480
input archived log thread=1 sequence=29 RECID=25 STAMP=1214525207
input archived log thread=1 sequence=30 RECID=26 STAMP=1214566144
input archived log thread=1 sequence=31 RECID=27 STAMP=1214567160
input archived log thread=1 sequence=32 RECID=28 STAMP=1214567222
input archived log thread=1 sequence=33 RECID=29 STAMP=1215547661
input archived log thread=1 sequence=34 RECID=30 STAMP=1215548202
channel ORA_DISK_1: starting piece 1 at 26-OCT-25
channel ORA_DISK_1: finished piece 1 at 26-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_26/o1_mf_annnn_TAG20251026T201642_nhwf2mb5_.bkp tag=TAG20251026T201642 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:15
Finished backup at 26-OCT-25

Starting backup at 26-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/PROD/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/PROD/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/PROD/undotbs01.dbf
input datafile file number=00018 name=/u01/app/oracle/oradata/PROD/stock01.dbf
input datafile file number=00009 name=/u01/app/oracle/oradata/PROD/udoy01.dbf
input datafile file number=00011 name=/u01/app/oracle/oradata/PROD/udoy03.dbf
input datafile file number=00012 name=/u01/app/oracle/oradata/PROD/amit01.dbf
input datafile file number=00014 name=/u01/app/oracle/oradata/PROD/amit03.dbf
input datafile file number=00017 name=/u01/app/oracle/oradata/PROD/avik03.dbf
input datafile file number=00005 name=/u01/app/oracle/oradata/PROD/dev01.dbf
input datafile file number=00016 name=/u01/app/oracle/oradata/PROD/avik02.dbf
input datafile file number=00008 name=/u01/app/oracle/oradata/PROD/dev03.dbf
input datafile file number=00010 name=/u01/app/oracle/oradata/PROD/udoy02.dbf
input datafile file number=00013 name=/u01/app/oracle/oradata/PROD/amit02.dbf
input datafile file number=00015 name=/u01/app/oracle/oradata/PROD/avik01.dbf
input datafile file number=00002 name=/u01/app/oracle/oradata/PROD/dev02.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 26-OCT-25
channel ORA_DISK_1: finished piece 1 at 26-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_26/o1_mf_nnndf_TAG20251026T201658_nhwf339k_.bkp tag=TAG20251026T201658 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:45
Finished backup at 26-OCT-25

Starting backup at 26-OCT-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=35 RECID=31 STAMP=1215548264
channel ORA_DISK_1: starting piece 1 at 26-OCT-25
channel ORA_DISK_1: finished piece 1 at 26-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_26/o1_mf_annnn_TAG20251026T201744_nhwf4jl4_.bkp tag=TAG20251026T201744 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 26-OCT-25

Starting Control File and SPFILE Autobackup at 26-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_26/o1_mf_s_1215548265_nhwf4m5g_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 26-OCT-25

_**TERMINAL 2 IN VM 2**_

login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.105                               │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Sun Oct 26 20:05:08 2025 from anirbanbasak.lan
[oracle@localhost ~]$ pwd
/home/oracle
[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ll
total 20808
-rw-r--r--. 1 oracle oinstall     1154 Oct 13 01:46 create_orcldb.sql
-rw-rw----. 1 oracle oinstall     1544 Oct  2 16:56 hc_orcl.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 13 02:09 hc_ORCLDB.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 26 20:07 hc_prod.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 12 23:13 hc_PRODP.dat
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall     1463 Oct 13 01:40 initORCLDB.ora
-rw-r--r--. 1 oracle oinstall     1113 Oct  2 16:50 initorcl.ora
-rw-r--r--. 1 oracle oinstall     1123 Oct  8 19:55 initprod.ora
-rw-r-----. 1 oracle oinstall       24 Oct  2 16:28 lkORCL
-rw-r-----. 1 oracle oinstall       24 Oct 13 01:46 lkORCLDB
-rw-r-----. 1 oracle oinstall       24 Sep 18 18:53 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Oct  2 16:31 orapworcl
-rw-r-----. 1 oracle oinstall     2048 Sep 18 18:55 orapwprod
-rw-r-----. 1 oracle oinstall 10600448 Oct  2 17:39 snapcf_orcl.f
-rw-r-----. 1 oracle oinstall 10633216 Oct 26 20:17 snapcf_prod.f
-rw-r-----. 1 oracle oinstall     2560 Oct 13 02:08 spfileORCLDB.ora
-rw-r-----. 1 oracle oinstall     3584 Oct  2 16:56 spfileorcl.ora
-rw-r-----. 1 oracle oinstall     3584 Oct 26 20:07 spfileprod.ora
[oracle@localhost dbs]$ cp orapwprod orapwprodc
[oracle@localhost dbs]$ ll
total 20812
-rw-r--r--. 1 oracle oinstall     1154 Oct 13 01:46 create_orcldb.sql
-rw-rw----. 1 oracle oinstall     1544 Oct  2 16:56 hc_orcl.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 13 02:09 hc_ORCLDB.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 26 20:07 hc_prod.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 12 23:13 hc_PRODP.dat
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall     1463 Oct 13 01:40 initORCLDB.ora
-rw-r--r--. 1 oracle oinstall     1113 Oct  2 16:50 initorcl.ora
-rw-r--r--. 1 oracle oinstall     1123 Oct  8 19:55 initprod.ora
-rw-r-----. 1 oracle oinstall       24 Oct  2 16:28 lkORCL
-rw-r-----. 1 oracle oinstall       24 Oct 13 01:46 lkORCLDB
-rw-r-----. 1 oracle oinstall       24 Sep 18 18:53 lkPROD
-rw-r-----. 1 oracle oinstall     2048 Oct  2 16:31 orapworcl
-rw-r-----. 1 oracle oinstall     2048 Sep 18 18:55 orapwprod
-rw-r-----. 1 oracle oinstall     2048 Oct 26 20:18 orapwprodc
-rw-r-----. 1 oracle oinstall 10600448 Oct  2 17:39 snapcf_orcl.f
-rw-r-----. 1 oracle oinstall 10633216 Oct 26 20:17 snapcf_prod.f
-rw-r-----. 1 oracle oinstall     2560 Oct 13 02:08 spfileORCLDB.ora
-rw-r-----. 1 oracle oinstall     3584 Oct  2 16:56 spfileorcl.ora
-rw-r-----. 1 oracle oinstall     3584 Oct 26 20:07 spfileprod.ora
[oracle@localhost dbs]$ scp orapwprodc oracle@192.168.31.36:/u01/app/oracle/product/19.0.0/dbhome_1/dbs
The authenticity of host '192.168.31.36 (192.168.31.36)' can't be established.
ECDSA key fingerprint is SHA256:IfdTx58KIqrAitLHrpCHgNQYwwH3AFCrLkZXQJd6YSM.
ECDSA key fingerprint is MD5:28:9d:85:30:46:3b:32:c8:04:b5:d1:11:7d:6d:31:cf.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '192.168.31.36' (ECDSA) to the list of known hosts.
oracle@192.168.31.36's password:
orapwprodc                                                                                              100% 2048   757.7KB/s   00:00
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

Last login: Sun Oct 26 19:16:43 2025 from anirbanbasak.lan
[oracle@localhost ~]$ pwd
/home/oracle
[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ll
total 60
-rw-r--r--. 1 oracle oinstall 1137 Oct 12 20:46 create_mydb.sql
-rw-rw----. 1 oracle oinstall 1544 Oct 12 21:26 hc_MYDB.dat
-rw-rw----. 1 oracle oinstall 1544 Oct 23 19:17 hc_orcl.dat
-rw-rw----. 1 oracle oinstall 1544 Oct 26 19:58 hc_prodc.dat
-rw-rw----. 1 oracle oinstall 1544 Oct 25 22:13 hc_prod.dat
-rw-r--r--. 1 oracle oinstall 1467 Oct 12 20:41 initMYDB.ora
-rwxr-xr-x. 1 oracle oinstall 3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall 1094 Oct 11 02:21 initorcl.ora
-rw-r-----. 1 oracle oinstall   24 Oct 12 20:09 lkMYDB
-rw-r-----. 1 oracle oinstall   24 Oct 25 22:03 lkPROD
-rw-r-----. 1 oracle oinstall 2048 Oct 11 01:58 orapworcl
-rw-r-----. 1 oracle oinstall 2048 Oct 25 22:05 orapwprod
-rw-r-----. 1 oracle oinstall 2560 Oct 12 21:21 spfileMYDB.ora
-rw-r-----. 1 oracle oinstall 3584 Oct 23 22:01 spfileorcl.ora
-rw-r-----. 1 oracle oinstall 3584 Oct 25 22:13 spfileprod.ora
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
-rw-rw----. 1 oracle oinstall 1544 Oct 25 22:13 hc_prod.dat
-rw-r-----. 1 oracle oinstall 3584 Oct 25 22:13 spfileprod.ora
-rw-rw----. 1 oracle oinstall 1544 Oct 26 19:58 hc_prodc.dat
-rw-r-----. 1 oracle oinstall 2048 Oct 26 20:21 orapwprodc
[oracle@localhost dbs]$ vi initprodc.ora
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
-rw-rw----. 1 oracle oinstall 1544 Oct 25 22:13 hc_prod.dat
-rw-r-----. 1 oracle oinstall 3584 Oct 25 22:13 spfileprod.ora
-rw-rw----. 1 oracle oinstall 1544 Oct 26 19:58 hc_prodc.dat
-rw-r-----. 1 oracle oinstall 2048 Oct 26 20:21 orapwprodc
-rw-r--r--. 1 oracle oinstall   17 Oct 26 20:22 initprodc.ora
[oracle@localhost dbs]$ vi /etc/oratab
[oracle@localhost dbs]$ . oraenv
ORACLE_SID = [oracle] ? prodc
The Oracle base has been set to /u01/app/oracle
[oracle@localhost dbs]$ netmgr
[oracle@localhost dbs]$ tnsping prod

TNS Ping Utility for Linux: Version 19.0.0.0.0 - Production on 26-OCT-2025 20:26:03

Copyright (c) 1997, 2019, Oracle.  All rights reserved.

Used parameter files:


Used TNSNAMES adapter to resolve the alias
Attempting to contact (DESCRIPTION = (ADDRESS_LIST = (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.31.105)(PORT = 1521))) (CONNECT_DATA = (SERVICE_NAME = prod)))
OK (0 msec)
[oracle@localhost dbs]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sun Oct 26 20:26:24 2025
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
SQL> !
[oracle@localhost dbs]$ rman target sys/oracle@prod

Recovery Manager: Release 19.0.0.0.0 - Production on Sun Oct 26 20:30:22 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=624012031)

RMAN> connect auxiliary sys/oracle

connected to auxiliary database: PROD (not mounted)

RMAN>   RUN {
    DUPLICATE DATABASE TO prodc FROM ACTIVE DATABASE
    SPFILE
    PARAMETER_VALUE_CONVERT('prod','prodc')
2> 3> 4> 5>     SET DB_FILE_NAME_CONVERT='/u01/app/oracle/oradata/PROD/','/u01/app/oracle/oradata/PRODC/'
    SET LOG_FILE_NAME_CONVERT='/u01/app/oracle/oradata/PROD/','/u01/app/oracle/oradata/PRODC/'
    SET CONTROL_FILES='/u01/app/oracle/oradata/PRODC/control01.ctl','/u01/app/oracle/fast_recovery_area/PRODC/control02.ctl
    SET DB_NAME ='prodc'
    NOFILENAMECHECK;
}6> 7> 8> 9> 10>

Starting Duplicate Db at 26-OCT-25
using target database control file instead of recovery catalog
allocated channel: ORA_AUX_DISK_1
channel ORA_AUX_DISK_1: SID=39 device type=DISK
current log archived

contents of Memory Script:
{
   restore clone from service  'prod' spfile to
 '/u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileprodc.ora';
   sql clone "alter system set spfile= ''/u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileprodc.ora''";
}
executing Memory Script

Starting restore at 26-OCT-25
using channel ORA_AUX_DISK_1

channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: restoring SPFILE
output file name=/u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileprodc.ora
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
Finished restore at 26-OCT-25

sql statement: alter system set spfile= ''/u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileprodc.ora''

contents of Memory Script:
{
   sql clone "alter system set  db_name =
 ''PRODC'' comment=
 ''duplicate'' scope=spfile";
   sql clone "alter system set  audit_file_dest =
 ''/u01/app/oracle/admin/prodc/adump'' comment=
 '''' scope=spfile";
   sql clone "alter system set  dispatchers =
 ''(PROTOCOL=TCP) (SERVICE=prodcXDB)'' comment=
 '''' scope=spfile";
   sql clone "alter system set  db_file_name_convert =
 ''/u01/app/oracle/oradata/PROD/'', ''/u01/app/oracle/oradata/PRODC/'' comment=
 '''' scope=spfile";
   sql clone "alter system set  LOG_FILE_NAME_CONVERT =
 ''/u01/app/oracle/oradata/PROD/'', ''/u01/app/oracle/oradata/PRODC/'' comment=
 '''' scope=spfile";
   sql clone "alter system set  CONTROL_FILES =
 ''/u01/app/oracle/oradata/PRODC/control01.ctl'', ''/u01/app/oracle/fast_recovery_area/PRODC/control02.ctl'' comment=
 '''' scope=spfile";
   sql clone "alter system set  db_name =
 ''prodc'' comment=
 '''' scope=spfile";
   shutdown clone immediate;
   startup clone nomount;
}
executing Memory Script

sql statement: alter system set  db_name =  ''PRODC'' comment= ''duplicate'' scope=spfile

sql statement: alter system set  audit_file_dest =  ''/u01/app/oracle/admin/prodc/adump'' comment= '''' scope=spfile

sql statement: alter system set  dispatchers =  ''(PROTOCOL=TCP) (SERVICE=prodcXDB)'' comment= '''' scope=spfile

sql statement: alter system set  db_file_name_convert =  ''/u01/app/oracle/oradata/PROD/'', ''/u01/app/oracle/oradata/PRODC'' scope=spfile

sql statement: alter system set  LOG_FILE_NAME_CONVERT =  ''/u01/app/oracle/oradata/PROD/'', ''/u01/app/oracle/oradata/PROD''' scope=spfile

sql statement: alter system set  CONTROL_FILES =  ''/u01/app/oracle/oradata/PRODC/control01.ctl'', ''/u01/app/oracle/fast_rODC/control02.ctl'' comment= '''' scope=spfile

sql statement: alter system set  db_name =  ''prodc'' comment= '''' scope=spfile

Oracle instance shut down

connected to auxiliary database (not started)
Oracle instance started

Total System Global Area    1543500144 bytes

Fixed Size                     8896880 bytes
Variable Size                889192448 bytes
Database Buffers             637534208 bytes
Redo Buffers                   7876608 bytes

contents of Memory Script:
{
   sql clone "alter system set  db_name =
 ''PROD'' comment=
 ''Modified by RMAN duplicate'' scope=spfile";
   sql clone "alter system set  db_unique_name =
 ''prodc'' comment=
 ''Modified by RMAN duplicate'' scope=spfile";
   shutdown clone immediate;
   startup clone force nomount
   restore clone from service  'prod' primary controlfile;
   alter clone database mount;
}
executing Memory Script

sql statement: alter system set  db_name =  ''PROD'' comment= ''Modified by RMAN duplicate'' scope=spfile

sql statement: alter system set  db_unique_name =  ''prodc'' comment= ''Modified by RMAN duplicate'' scope=spfile

Oracle instance shut down

Oracle instance started

Total System Global Area    1543500144 bytes

Fixed Size                     8896880 bytes
Variable Size                889192448 bytes
Database Buffers             637534208 bytes
Redo Buffers                   7876608 bytes

Starting restore at 26-OCT-25
allocated channel: ORA_AUX_DISK_1
channel ORA_AUX_DISK_1: SID=34 device type=DISK

channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: restoring control file
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:02
output file name=/u01/app/oracle/oradata/PRODC/control01.ctl
output file name=/u01/app/oracle/fast_recovery_area/PRODC/control02.ctl
Finished restore at 26-OCT-25

database mounted
RMAN-05158: WARNING: auxiliary (logfile) file name /u01/app/log/redo01b.log conflicts with a file used by the target databa
RMAN-05158: WARNING: auxiliary (logfile) file name /u01/app/log/redo01c.log conflicts with a file used by the target databa
RMAN-05158: WARNING: auxiliary (logfile) file name /u01/app/log/redo01a.log conflicts with a file used by the target databa
RMAN-05158: WARNING: auxiliary (logfile) file name /u01/app/log/redo02a.log conflicts with a file used by the target databa
RMAN-05158: WARNING: auxiliary (logfile) file name /u01/app/log/redo02c.log conflicts with a file used by the target databa
RMAN-05158: WARNING: auxiliary (logfile) file name /u01/app/log/redo02b.log conflicts with a file used by the target databa
RMAN-05158: WARNING: auxiliary (logfile) file name /u01/app/log/redo03a.log conflicts with a file used by the target databa
RMAN-05158: WARNING: auxiliary (logfile) file name /u01/app/log/redo03b.log conflicts with a file used by the target databa
RMAN-05158: WARNING: auxiliary (logfile) file name /u01/app/log/redo03c.log conflicts with a file used by the target databa
RMAN-05158: WARNING: auxiliary (logfile) file name /u01/app/log/redo04a.log conflicts with a file used by the target databa

contents of Memory Script:
{
   set newname for datafile  1 to
 "/u01/app/oracle/oradata/PRODC/system01.dbf";
   set newname for datafile  2 to
 "/u01/app/oracle/oradata/PRODC/dev02.dbf";
   set newname for datafile  3 to
 "/u01/app/oracle/oradata/PRODC/sysaux01.dbf";
   set newname for datafile  4 to
 "/u01/app/oracle/oradata/PRODC/undotbs01.dbf";
   set newname for datafile  5 to
 "/u01/app/oracle/oradata/PRODC/dev01.dbf";
   set newname for datafile  7 to
 "/u01/app/oracle/oradata/PRODC/users01.dbf";
   set newname for datafile  8 to
 "/u01/app/oracle/oradata/PRODC/dev03.dbf";
   set newname for datafile  9 to
 "/u01/app/oracle/oradata/PRODC/udoy01.dbf";
   set newname for datafile  10 to
 "/u01/app/oracle/oradata/PRODC/udoy02.dbf";
   set newname for datafile  11 to
 "/u01/app/oracle/oradata/PRODC/udoy03.dbf";
   set newname for datafile  12 to
 "/u01/app/oracle/oradata/PRODC/amit01.dbf";
   set newname for datafile  13 to
 "/u01/app/oracle/oradata/PRODC/amit02.dbf";
   set newname for datafile  14 to
 "/u01/app/oracle/oradata/PRODC/amit03.dbf";
   set newname for datafile  15 to
 "/u01/app/oracle/oradata/PRODC/avik01.dbf";
   set newname for datafile  16 to
 "/u01/app/oracle/oradata/PRODC/avik02.dbf";
   set newname for datafile  17 to
 "/u01/app/oracle/oradata/PRODC/avik03.dbf";
   set newname for datafile  18 to
 "/u01/app/oracle/oradata/PRODC/stock01.dbf";
   restore
   from  nonsparse   from service
 'prod'   clone database
   ;
   sql 'alter system archive log current';
}
executing Memory Script

executing command: SET NEWNAME

executing command: SET NEWNAME

executing command: SET NEWNAME

executing command: SET NEWNAME

executing command: SET NEWNAME

executing command: SET NEWNAME

executing command: SET NEWNAME

executing command: SET NEWNAME

executing command: SET NEWNAME

executing command: SET NEWNAME

executing command: SET NEWNAME

executing command: SET NEWNAME

executing command: SET NEWNAME

executing command: SET NEWNAME

executing command: SET NEWNAME

executing command: SET NEWNAME

executing command: SET NEWNAME

Starting restore at 26-OCT-25
using channel ORA_AUX_DISK_1

channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00001 to /u01/app/oracle/oradata/PRODC/system01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:25
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00002 to /u01/app/oracle/oradata/PRODC/dev02.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00003 to /u01/app/oracle/oradata/PRODC/sysaux01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:26
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00004 to /u01/app/oracle/oradata/PRODC/undotbs01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:07
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00005 to /u01/app/oracle/oradata/PRODC/dev01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00007 to /u01/app/oracle/oradata/PRODC/users01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00008 to /u01/app/oracle/oradata/PRODC/dev03.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00009 to /u01/app/oracle/oradata/PRODC/udoy01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00010 to /u01/app/oracle/oradata/PRODC/udoy02.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00011 to /u01/app/oracle/oradata/PRODC/udoy03.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:02
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00012 to /u01/app/oracle/oradata/PRODC/amit01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00013 to /u01/app/oracle/oradata/PRODC/amit02.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00014 to /u01/app/oracle/oradata/PRODC/amit03.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00015 to /u01/app/oracle/oradata/PRODC/avik01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00016 to /u01/app/oracle/oradata/PRODC/avik02.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00017 to /u01/app/oracle/oradata/PRODC/avik03.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00018 to /u01/app/oracle/oradata/PRODC/stock01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:07
Finished restore at 26-OCT-25

sql statement: alter system archive log current
current log archived

contents of Memory Script:
{
   restore clone force from service  'prod'
           archivelog from scn  3383950;
   switch clone datafile all;
}
executing Memory Script

Starting restore at 26-OCT-25
using channel ORA_AUX_DISK_1

channel ORA_AUX_DISK_1: starting archived log restore to default destination
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: restoring archived log
archived log thread=1 sequence=37
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
channel ORA_AUX_DISK_1: starting archived log restore to default destination
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: restoring archived log
archived log thread=1 sequence=38
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:02
Finished restore at 26-OCT-25

datafile 1 switched to datafile copy
input datafile copy RECID=18 STAMP=1215549267 file name=/u01/app/oracle/oradata/PRODC/system01.dbf
datafile 2 switched to datafile copy
input datafile copy RECID=19 STAMP=1215549267 file name=/u01/app/oracle/oradata/PRODC/dev02.dbf
datafile 3 switched to datafile copy
input datafile copy RECID=20 STAMP=1215549267 file name=/u01/app/oracle/oradata/PRODC/sysaux01.dbf
datafile 4 switched to datafile copy
input datafile copy RECID=21 STAMP=1215549267 file name=/u01/app/oracle/oradata/PRODC/undotbs01.dbf
datafile 5 switched to datafile copy
input datafile copy RECID=22 STAMP=1215549267 file name=/u01/app/oracle/oradata/PRODC/dev01.dbf
datafile 7 switched to datafile copy
input datafile copy RECID=23 STAMP=1215549267 file name=/u01/app/oracle/oradata/PRODC/users01.dbf
datafile 8 switched to datafile copy
input datafile copy RECID=24 STAMP=1215549267 file name=/u01/app/oracle/oradata/PRODC/dev03.dbf
datafile 9 switched to datafile copy
input datafile copy RECID=25 STAMP=1215549267 file name=/u01/app/oracle/oradata/PRODC/udoy01.dbf
datafile 10 switched to datafile copy
input datafile copy RECID=26 STAMP=1215549267 file name=/u01/app/oracle/oradata/PRODC/udoy02.dbf
datafile 11 switched to datafile copy
input datafile copy RECID=27 STAMP=1215549267 file name=/u01/app/oracle/oradata/PRODC/udoy03.dbf
datafile 12 switched to datafile copy
input datafile copy RECID=28 STAMP=1215549267 file name=/u01/app/oracle/oradata/PRODC/amit01.dbf
datafile 13 switched to datafile copy
input datafile copy RECID=29 STAMP=1215549267 file name=/u01/app/oracle/oradata/PRODC/amit02.dbf
datafile 14 switched to datafile copy
input datafile copy RECID=30 STAMP=1215549267 file name=/u01/app/oracle/oradata/PRODC/amit03.dbf
datafile 15 switched to datafile copy
input datafile copy RECID=31 STAMP=1215549267 file name=/u01/app/oracle/oradata/PRODC/avik01.dbf
datafile 16 switched to datafile copy
input datafile copy RECID=32 STAMP=1215549267 file name=/u01/app/oracle/oradata/PRODC/avik02.dbf
datafile 17 switched to datafile copy
input datafile copy RECID=33 STAMP=1215549267 file name=/u01/app/oracle/oradata/PRODC/avik03.dbf
datafile 18 switched to datafile copy
input datafile copy RECID=34 STAMP=1215549267 file name=/u01/app/oracle/oradata/PRODC/stock01.dbf

contents of Memory Script:
{
   set until scn  3384885;
   recover
   clone database
    delete archivelog
   ;
}
executing Memory Script

executing command: SET until clause

Starting recover at 26-OCT-25
using channel ORA_AUX_DISK_1

starting media recovery

archived log for thread 1 with sequence 37 is already on disk as file /u01/app/oracle/fast_recovery_area/PRODC/archivelog/2_1_37_nhwg3ryb_.arc
archived log for thread 1 with sequence 38 is already on disk as file /u01/app/oracle/fast_recovery_area/PRODC/archivelog/2_1_38_nhwg3t19_.arc
archived log file name=/u01/app/oracle/fast_recovery_area/PRODC/archivelog/2025_10_26/o1_mf_1_37_nhwg3ryb_.arc thread=1 seq
archived log file name=/u01/app/oracle/fast_recovery_area/PRODC/archivelog/2025_10_26/o1_mf_1_38_nhwg3t19_.arc thread=1 seq
media recovery complete, elapsed time: 00:00:01
Finished recover at 26-OCT-25

contents of Memory Script:
{
   delete clone force archivelog all;
}
executing Memory Script

released channel: ORA_AUX_DISK_1
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=69 device type=DISK
deleted archived log
archived log file name=/u01/app/oracle/fast_recovery_area/PRODC/archivelog/2025_10_26/o1_mf_1_37_nhwg3ryb_.arc RECID=1 STAM
deleted archived log
archived log file name=/u01/app/oracle/fast_recovery_area/PRODC/archivelog/2025_10_26/o1_mf_1_38_nhwg3t19_.arc RECID=2 STAM
Deleted 2 objects

Oracle instance started

Total System Global Area    1543500144 bytes

Fixed Size                     8896880 bytes
Variable Size                889192448 bytes
Database Buffers             637534208 bytes
Redo Buffers                   7876608 bytes

contents of Memory Script:
{
   sql clone "alter system set  db_name =
 ''PRODC'' comment=
 ''Reset to original value by RMAN'' scope=spfile";
   sql clone "alter system reset  db_unique_name scope=spfile";
}
executing Memory Script

sql statement: alter system set  db_name =  ''PRODC'' comment= ''Reset to original value by RMAN'' scope=spfile

sql statement: alter system reset  db_unique_name scope=spfile
Oracle instance started

Total System Global Area    1543500144 bytes

Fixed Size                     8896880 bytes
Variable Size                889192448 bytes
Database Buffers             637534208 bytes
Redo Buffers                   7876608 bytes
sql statement: CREATE CONTROLFILE REUSE SET DATABASE "PRODC" RESETLOGS ARCHIVELOG
  MAXLOGFILES     16
  MAXLOGMEMBERS      5
  MAXDATAFILES      100
  MAXINSTANCES     8
  MAXLOGHISTORY      292
 LOGFILE
  GROUP     1 ( '/u01/app/log/redo01b.log', '/u01/app/log/redo01c.log', '/u01/app/oracle/oradata/PRODC/redo01.log', '/u01/alog' ) SIZE 200 M  REUSE,
  GROUP     2 ( '/u01/app/oracle/oradata/PRODC/redo02.log', '/u01/app/log/redo02a.log', '/u01/app/log/redo02c.log', '/u01/alog' ) SIZE 200 M  REUSE,
  GROUP     3 ( '/u01/app/log/redo03a.log', '/u01/app/log/redo03b.log', '/u01/app/log/redo03c.log', '/u01/app/oracle/oradatlog' ) SIZE 200 M  REUSE,
  GROUP     4 ( '/u01/app/oracle/oradata/PRODC/redo04.log', '/u01/app/log/redo04a.log' ) SIZE 20 M  REUSE
 DATAFILE
  '/u01/app/oracle/oradata/PRODC/system01.dbf'
 CHARACTER SET AL32UTF8


contents of Memory Script:
{
   set newname for tempfile  1 to
 "/u01/app/oracle/oradata/PRODC/temp01.dbf";
   set newname for tempfile  2 to
 "/u01/app/oracle/oradata/PRODC/temp_new01.dbf";
   set newname for tempfile  3 to
 "/u01/app/oracle/oradata/PRODC/temp01a.dbf";
   set newname for tempfile  4 to
 "/u01/app/oracle/oradata/PRODC/temp_new02.dbf";
   switch clone tempfile all;
   catalog clone datafilecopy  "/u01/app/oracle/oradata/PRODC/dev02.dbf",
 "/u01/app/oracle/oradata/PRODC/sysaux01.dbf",
 "/u01/app/oracle/oradata/PRODC/undotbs01.dbf",
 "/u01/app/oracle/oradata/PRODC/dev01.dbf",
 "/u01/app/oracle/oradata/PRODC/users01.dbf",
 "/u01/app/oracle/oradata/PRODC/dev03.dbf",
 "/u01/app/oracle/oradata/PRODC/udoy01.dbf",
 "/u01/app/oracle/oradata/PRODC/udoy02.dbf",
 "/u01/app/oracle/oradata/PRODC/udoy03.dbf",
 "/u01/app/oracle/oradata/PRODC/amit01.dbf",
 "/u01/app/oracle/oradata/PRODC/amit02.dbf",
 "/u01/app/oracle/oradata/PRODC/amit03.dbf",
 "/u01/app/oracle/oradata/PRODC/avik01.dbf",
 "/u01/app/oracle/oradata/PRODC/avik02.dbf",
 "/u01/app/oracle/oradata/PRODC/avik03.dbf",
 "/u01/app/oracle/oradata/PRODC/stock01.dbf";
   switch clone datafile all;
}
executing Memory Script

executing command: SET NEWNAME

executing command: SET NEWNAME

executing command: SET NEWNAME

executing command: SET NEWNAME

renamed tempfile 1 to /u01/app/oracle/oradata/PRODC/temp01.dbf in control file
renamed tempfile 2 to /u01/app/oracle/oradata/PRODC/temp_new01.dbf in control file
renamed tempfile 3 to /u01/app/oracle/oradata/PRODC/temp01a.dbf in control file
renamed tempfile 4 to /u01/app/oracle/oradata/PRODC/temp_new02.dbf in control file

cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/PRODC/dev02.dbf RECID=1 STAMP=1215549296
cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/PRODC/sysaux01.dbf RECID=2 STAMP=1215549296
cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/PRODC/undotbs01.dbf RECID=3 STAMP=1215549296
cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/PRODC/dev01.dbf RECID=4 STAMP=1215549296
cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/PRODC/users01.dbf RECID=5 STAMP=1215549296
cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/PRODC/dev03.dbf RECID=6 STAMP=1215549296
cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/PRODC/udoy01.dbf RECID=7 STAMP=1215549296
cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/PRODC/udoy02.dbf RECID=8 STAMP=1215549296
cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/PRODC/udoy03.dbf RECID=9 STAMP=1215549296
cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/PRODC/amit01.dbf RECID=10 STAMP=1215549296
cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/PRODC/amit02.dbf RECID=11 STAMP=1215549296
cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/PRODC/amit03.dbf RECID=12 STAMP=1215549296
cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/PRODC/avik01.dbf RECID=13 STAMP=1215549296
cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/PRODC/avik02.dbf RECID=14 STAMP=1215549296
cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/PRODC/avik03.dbf RECID=15 STAMP=1215549296
cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/PRODC/stock01.dbf RECID=16 STAMP=1215549296

datafile 2 switched to datafile copy
input datafile copy RECID=1 STAMP=1215549296 file name=/u01/app/oracle/oradata/PRODC/dev02.dbf
datafile 3 switched to datafile copy
input datafile copy RECID=2 STAMP=1215549296 file name=/u01/app/oracle/oradata/PRODC/sysaux01.dbf
datafile 4 switched to datafile copy
input datafile copy RECID=3 STAMP=1215549296 file name=/u01/app/oracle/oradata/PRODC/undotbs01.dbf
datafile 5 switched to datafile copy
input datafile copy RECID=4 STAMP=1215549296 file name=/u01/app/oracle/oradata/PRODC/dev01.dbf
datafile 7 switched to datafile copy
input datafile copy RECID=5 STAMP=1215549296 file name=/u01/app/oracle/oradata/PRODC/users01.dbf
datafile 8 switched to datafile copy
input datafile copy RECID=6 STAMP=1215549296 file name=/u01/app/oracle/oradata/PRODC/dev03.dbf
datafile 9 switched to datafile copy
input datafile copy RECID=7 STAMP=1215549296 file name=/u01/app/oracle/oradata/PRODC/udoy01.dbf
datafile 10 switched to datafile copy
input datafile copy RECID=8 STAMP=1215549296 file name=/u01/app/oracle/oradata/PRODC/udoy02.dbf
datafile 11 switched to datafile copy
input datafile copy RECID=9 STAMP=1215549296 file name=/u01/app/oracle/oradata/PRODC/udoy03.dbf
datafile 12 switched to datafile copy
input datafile copy RECID=10 STAMP=1215549296 file name=/u01/app/oracle/oradata/PRODC/amit01.dbf
datafile 13 switched to datafile copy
input datafile copy RECID=11 STAMP=1215549296 file name=/u01/app/oracle/oradata/PRODC/amit02.dbf
datafile 14 switched to datafile copy
input datafile copy RECID=12 STAMP=1215549296 file name=/u01/app/oracle/oradata/PRODC/amit03.dbf
datafile 15 switched to datafile copy
input datafile copy RECID=13 STAMP=1215549296 file name=/u01/app/oracle/oradata/PRODC/avik01.dbf
datafile 16 switched to datafile copy
input datafile copy RECID=14 STAMP=1215549296 file name=/u01/app/oracle/oradata/PRODC/avik02.dbf
datafile 17 switched to datafile copy
input datafile copy RECID=15 STAMP=1215549296 file name=/u01/app/oracle/oradata/PRODC/avik03.dbf
datafile 18 switched to datafile copy
input datafile copy RECID=16 STAMP=1215549296 file name=/u01/app/oracle/oradata/PRODC/stock01.dbf

contents of Memory Script:
{
   Alter clone database open resetlogs;
}
executing Memory Script

RMAN-00571: ===========================================================
RMAN-00569: =============== ERROR MESSAGE STACK FOLLOWS ===============
RMAN-00571: ===========================================================
RMAN-03002: failure of Duplicate Db command at 10/26/2025 20:35:01
RMAN-05501: aborting duplication of target database
RMAN-03015: error occurred in stored script Memory Script
RMAN-06136: Oracle error from auxiliary database: ORA-00344: unable to re-create online log '/u01/app/log/redo01b.log'
ORA-27040: file create error, unable to create file
Linux-x86_64 Error: 2: No such file or directory
Additional information: 1

_**TERMIANL 2 IN VM 5:**_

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

Last login: Sun Oct 26 20:07:01 2025 from anirbanbasak.lan
[oracle@localhost ~]$ pwd
/home/oracle
[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ll
total 68
-rw-r--r--. 1 oracle oinstall 1137 Oct 12 20:46 create_mydb.sql
-rw-rw----. 1 oracle oinstall 1544 Oct 12 21:26 hc_MYDB.dat
-rw-rw----. 1 oracle oinstall 1544 Oct 23 19:17 hc_orcl.dat
-rw-rw----. 1 oracle oinstall 1544 Oct 26 19:58 hc_prodc.dat
-rw-rw----. 1 oracle oinstall 1544 Oct 25 22:13 hc_prod.dat
-rw-r--r--. 1 oracle oinstall 1467 Oct 12 20:41 initMYDB.ora
-rwxr-xr-x. 1 oracle oinstall 3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall 1094 Oct 11 02:21 initorcl.ora
-rw-r--r--. 1 oracle oinstall   17 Oct 26 20:22 initprodc.ora
-rw-r-----. 1 oracle oinstall   24 Oct 12 20:09 lkMYDB
-rw-r-----. 1 oracle oinstall   24 Oct 25 22:03 lkPROD
-rw-r-----. 1 oracle oinstall 2048 Oct 11 01:58 orapworcl
-rw-r-----. 1 oracle oinstall 2048 Oct 25 22:05 orapwprod
-rw-r-----. 1 oracle oinstall 2048 Oct 26 20:21 orapwprodc
-rw-r-----. 1 oracle oinstall 2560 Oct 12 21:21 spfileMYDB.ora
-rw-r-----. 1 oracle oinstall 3584 Oct 23 22:01 spfileorcl.ora
-rw-r-----. 1 oracle oinstall 3584 Oct 25 22:13 spfileprod.ora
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
[oracle@localhost dbs]$ mkdir -p /u01/app/oracle/admin/prodc/adump /u01/app/oracle/oradata/PRODC /u01/app/oracle/fast_recovery_area/PRODC
[oracle@localhost dbs]$





