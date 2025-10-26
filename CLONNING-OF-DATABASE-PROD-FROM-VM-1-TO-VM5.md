HOW TO DO CLONNING OF DATABASE PROD FROM VM 1 TO VM 5 AS PRODC:

login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.98                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Sun Oct 26 18:27:31 2025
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
SHADB:/u01/app/oracle/product/19.0.0/dbhome_1:N

prod:/u01/app/oracle/product/19.0.0/dbhome_1:N
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sun Oct 26 19:01:07 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area 1526722880 bytes
Fixed Size                  8896832 bytes
Variable Size             922746880 bytes
Database Buffers          587202560 bytes
Redo Buffers                7876608 bytes
Database mounted.
Database opened.
SQL> !netmgr

SQL> !lsnrctl start listener

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 26-OCT-2025 19:07:36

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Starting /u01/app/oracle/product/19.0.0/dbhome_1/bin/tnslsnr: please wait...

TNSLSNR for Linux: Version 19.0.0.0.0 - Production
System parameter file is /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Log messages written to /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Listening on: (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=192.168.31.98)(PORT=1521)))

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=192.168.31.98)(PORT=1521)))
STATUS of the LISTENER
------------------------
Alias                     listener
Version                   TNSLSNR for Linux: Version 19.0.0.0.0 - Production
Start Date                26-OCT-2025 19:07:36
Uptime                    0 days 0 hr. 0 min. 0 sec
Trace Level               off
Security                  ON: Local OS Authentication
SNMP                      OFF
Listener Parameter File   /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Listener Log File         /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Listening Endpoints Summary...
  (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=192.168.31.98)(PORT=1521)))
Services Summary...
Service "prod" has 1 instance(s).
  Instance "prod", status UNKNOWN, has 1 handler(s) for this service...
The command completed successfully

SQL> !rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Sun Oct 26 19:08:13 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=627048092)

RMAN> list backup;

using target database control file instead of recovery catalog

List of Backup Sets
===================


BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
15      305.48M    DISK        00:00:04     25-OCT-25
        BP Key: 15   Status: AVAILABLE  Compressed: NO  Tag: TAG20251025T211327
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_25/o1_mf_annnn_TAG20251025T211327_nhsw0zk3_.bkp

  List of Archived Logs in backup set 15
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    5       2011983    22-OCT-25 2033673    22-OCT-25
  1    6       2033673    22-OCT-25 2033718    22-OCT-25
  1    7       2033718    22-OCT-25 2134930    23-OCT-25
  1    8       2134930    23-OCT-25 2135925    23-OCT-25
  1    9       2135925    23-OCT-25 2137948    23-OCT-25
  1    10      2137948    23-OCT-25 2137997    23-OCT-25
  1    11      2137997    23-OCT-25 2138548    23-OCT-25
  1    12      2138548    23-OCT-25 2138623    23-OCT-25
  1    13      2138623    23-OCT-25 2238738    24-OCT-25
  1    14      2238738    24-OCT-25 2248924    24-OCT-25
  1    15      2248924    24-OCT-25 2390473    25-OCT-25
  1    16      2390473    25-OCT-25 2398180    25-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
16      Full    1.18G      DISK        00:00:35     25-OCT-25
        BP Key: 16   Status: AVAILABLE  Compressed: NO  Tag: TAG20251025T211334
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_25/o1_mf_nnndf_TAG20251025T211334_nhsw1b3w_.bkp
  List of Datafiles in backup set 16
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1       Full 2398257    25-OCT-25              NO    /u01/app/oracle/oradata/PROD/system01.dbf
  3       Full 2398257    25-OCT-25 2398314      NO    /u01/app/oracle/oradata/PROD/sysaux01.dbf
  4       Full 2398257    25-OCT-25 2398262      NO    /u01/app/oracle/oradata/PROD/undotbs01.dbf
  7       Full 2398257    25-OCT-25              NO    /u01/app/oracle/oradata/PROD/users01.dbf

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
17      270.50K    DISK        00:00:00     25-OCT-25
        BP Key: 17   Status: AVAILABLE  Compressed: NO  Tag: TAG20251025T211421
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_25/o1_mf_annnn_TAG20251025T211421_nhsw2o6r_.bkp

  List of Archived Logs in backup set 17
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    17      2398180    25-OCT-25 2398335    25-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
18      Full    10.20M     DISK        00:00:00     25-OCT-25
        BP Key: 18   Status: AVAILABLE  Compressed: NO  Tag: TAG20251025T211422
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_25/o1_mf_s_1215465262_nhsw2pxk_.bkp
  SPFILE Included: Modification time: 25-OCT-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 2398348      Ckp time: 25-OCT-25

RMAN> delete backup;

allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=67 device type=DISK

List of Backup Pieces
BP Key  BS Key  Pc# Cp# Status      Device Type Piece Name
------- ------- --- --- ----------- ----------- ----------
15      15      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_25/o1_mf_annnn_TAG20251025T211327_nhsw0zk3_.bkp
16      16      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_25/o1_mf_nnndf_TAG20251025T211334_nhsw1b3w_.bkp
17      17      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_25/o1_mf_annnn_TAG20251025T211421_nhsw2o6r_.bkp
18      18      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_25/o1_mf_s_1215465262_nhsw2pxk_.bkp

Do you really want to delete the above objects (enter YES or NO)? yes
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_25/o1_mf_annnn_TAG20251025T211327_nhsw0zk3_.bkp RECID=15 STAMP=1215465207
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_25/o1_mf_nnndf_TAG20251025T211334_nhsw1b3w_.bkp RECID=16 STAMP=1215465218
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_25/o1_mf_annnn_TAG20251025T211421_nhsw2o6r_.bkp RECID=17 STAMP=1215465261
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_25/o1_mf_s_1215465262_nhsw2pxk_.bkp RECID=18 STAMP=1215465262
Deleted 4 objects


RMAN> list backup;

specification does not match any backup in the repository

RMAN> backup database plus archivelog;


Starting backup at 26-OCT-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=5 RECID=1 STAMP=1215211000
input archived log thread=1 sequence=6 RECID=2 STAMP=1215211049
input archived log thread=1 sequence=7 RECID=3 STAMP=1215217185
input archived log thread=1 sequence=8 RECID=4 STAMP=1215217551
input archived log thread=1 sequence=9 RECID=5 STAMP=1215219350
input archived log thread=1 sequence=10 RECID=6 STAMP=1215219413
input archived log thread=1 sequence=11 RECID=7 STAMP=1215219903
input archived log thread=1 sequence=12 RECID=8 STAMP=1215219956
input archived log thread=1 sequence=13 RECID=9 STAMP=1215379309
input archived log thread=1 sequence=14 RECID=10 STAMP=1215381621
input archived log thread=1 sequence=15 RECID=11 STAMP=1215465150
input archived log thread=1 sequence=16 RECID=12 STAMP=1215465206
input archived log thread=1 sequence=17 RECID=13 STAMP=1215465260
input archived log thread=1 sequence=18 RECID=14 STAMP=1215543708
input archived log thread=1 sequence=19 RECID=15 STAMP=1215544152
channel ORA_DISK_1: starting piece 1 at 26-OCT-25
channel ORA_DISK_1: finished piece 1 at 26-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_26/o1_mf_annnn_TAG20251026T190912_nhw94111_.bkp tag=TAG20251026T190912 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:16
Finished backup at 26-OCT-25

Starting backup at 26-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/PROD/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/PROD/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/PROD/undotbs01.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 26-OCT-25
channel ORA_DISK_1: finished piece 1 at 26-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_26/o1_mf_nnndf_TAG20251026T190928_nhw94jfb_.bkp tag=TAG20251026T190928 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:35
Finished backup at 26-OCT-25

Starting backup at 26-OCT-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=20 RECID=16 STAMP=1215544203
channel ORA_DISK_1: starting piece 1 at 26-OCT-25
channel ORA_DISK_1: finished piece 1 at 26-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_26/o1_mf_annnn_TAG20251026T191003_nhw95msx_.bkp tag=TAG20251026T191003 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 26-OCT-25

Starting Control File and SPFILE Autobackup at 26-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_26/o1_mf_s_1215544204_nhw95ojl_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 26-OCT-25

RMAN> CLONNING OF DATABASE PROD FROM VM 1 TO VM5

_**TERMINAL 2**_

login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.98                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Sun Oct 26 18:28:29 2025 from anirbanbasak.lan
[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ll
total 20772
-rw-r--r--. 1 oracle oinstall     1145 Oct 14 14:06 create_shadb.sql
-rw-rw----. 1 oracle oinstall     1544 Oct 25 19:18 hc_orcl.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 26 19:01 hc_prod.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 14 14:31 hc_SHADB.dat
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall     1101 Oct  4 17:26 initprod.ora_bkp
-rw-r--r--. 1 oracle oinstall     1453 Oct 14 13:49 initSHADB.ora
-rw-r-----. 1 oracle oinstall       24 Sep 30 21:07 lkORCL
-rw-r-----. 1 oracle oinstall       24 Oct 22 22:14 lkPROD
-rw-r-----. 1 oracle oinstall       24 Oct 14 14:07 lkSHADB
-rw-r-----. 1 oracle oinstall     2048 Sep 30 21:09 orapworcl
-rw-r-----. 1 oracle oinstall     2048 Oct 22 22:16 orapwprod
-rw-r-----. 1 oracle oinstall 10600448 Oct 25 19:38 snapcf_orcl.f
-rw-r-----. 1 oracle oinstall 10600448 Oct 26 19:10 snapcf_prod.f
-rw-r-----. 1 oracle oinstall     3584 Oct 25 19:18 spfileorcl.ora
-rw-r-----. 1 oracle oinstall     3584 Oct 26 19:01 spfileprod.ora
-rw-r-----. 1 oracle oinstall     3584 Oct  4 21:54 spfileprod.ora_bkp03-10-25
-rw-r-----. 1 oracle oinstall     2560 Oct 14 14:27 spfileSHADB.ora
[oracle@localhost dbs]$ cp orapwprod orapwprodc
[oracle@localhost dbs]$ ll
total 20776
-rw-r--r--. 1 oracle oinstall     1145 Oct 14 14:06 create_shadb.sql
-rw-rw----. 1 oracle oinstall     1544 Oct 25 19:18 hc_orcl.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 26 19:01 hc_prod.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 14 14:31 hc_SHADB.dat
-rwxr-xr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall     1101 Oct  4 17:26 initprod.ora_bkp
-rw-r--r--. 1 oracle oinstall     1453 Oct 14 13:49 initSHADB.ora
-rw-r-----. 1 oracle oinstall       24 Sep 30 21:07 lkORCL
-rw-r-----. 1 oracle oinstall       24 Oct 22 22:14 lkPROD
-rw-r-----. 1 oracle oinstall       24 Oct 14 14:07 lkSHADB
-rw-r-----. 1 oracle oinstall     2048 Sep 30 21:09 orapworcl
-rw-r-----. 1 oracle oinstall     2048 Oct 22 22:16 orapwprod
-rw-r-----. 1 oracle oinstall     2048 Oct 26 19:14 orapwprodc
-rw-r-----. 1 oracle oinstall 10600448 Oct 25 19:38 snapcf_orcl.f
-rw-r-----. 1 oracle oinstall 10600448 Oct 26 19:10 snapcf_prod.f
-rw-r-----. 1 oracle oinstall     3584 Oct 25 19:18 spfileorcl.ora
-rw-r-----. 1 oracle oinstall     3584 Oct 26 19:01 spfileprod.ora
-rw-r-----. 1 oracle oinstall     3584 Oct  4 21:54 spfileprod.ora_bkp03-10-25
-rw-r-----. 1 oracle oinstall     2560 Oct 14 14:27 spfileSHADB.ora
[oracle@localhost dbs]$ scp orapwprodc oracle@192.168.31.36:/u01/app/oracle/product/19.0.0/dbhome_1/dbs
The authenticity of host '192.168.31.36 (192.168.31.36)' can't be established.
ECDSA key fingerprint is SHA256:IfdTx58KIqrAitLHrpCHgNQYwwH3AFCrLkZXQJd6YSM.
ECDSA key fingerprint is MD5:28:9d:85:30:46:3b:32:c8:04:b5:d1:11:7d:6d:31:cf.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '192.168.31.36' (ECDSA) to the list of known hosts.
oracle@192.168.31.36's password:
orapwprodc                                                                                              100% 2048   724.9KB/s   00:00
[oracle@localhost dbs]$


_**VM 5 TERMINAL 1**_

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

Last login: Sun Oct 26 18:58:39 2025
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
MYDB:/u01/app/oracle/product/19.0.0/dbhome_1:N

prod:/u01/app/oracle/product/19.0.0/dbhome_1:N
[oracle@localhost ~]$ pwd
/home/oracle
[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ll
total 64
-rw-r--r--. 1 oracle oinstall 1137 Oct 12 20:46 create_mydb.sql
-rw-rw----. 1 oracle oinstall 1544 Oct 12 21:26 hc_MYDB.dat
-rw-rw----. 1 oracle oinstall 1544 Oct 23 19:17 hc_orcl.dat
-rw-rw----. 1 oracle oinstall 1544 Oct 25 22:13 hc_prod.dat
-rw-r--r--. 1 oracle oinstall 1467 Oct 12 20:41 initMYDB.ora
-rwxr-xr-x. 1 oracle oinstall 3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall 1094 Oct 11 02:21 initorcl.ora
-rw-r--r--. 1 oracle oinstall   17 Oct 26 19:20 initprodc.ora
-rw-r-----. 1 oracle oinstall   24 Oct 12 20:09 lkMYDB
-rw-r-----. 1 oracle oinstall   24 Oct 25 22:03 lkPROD
-rw-r-----. 1 oracle oinstall 2048 Oct 11 01:58 orapworcl
-rw-r-----. 1 oracle oinstall 2048 Oct 25 22:05 orapwprod
-rw-r-----. 1 oracle oinstall 2048 Oct 26 19:18 orapwprodc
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
*.control_files='/u01/app/oracle/oradata/ORCL/control01.ctl','/u01/app/oracle/fast_recovery_area/ORCL/control0                                                2.ctl'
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

_**TERMINAL 2 OF VM 5:**_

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

Last login: Sun Oct 26 18:59:27 2025 from anirbanbasak.lan
[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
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
-rw-rw----. 1 oracle oinstall 1544 Oct 25 22:13 hc_prod.dat
-rw-r-----. 1 oracle oinstall 3584 Oct 25 22:13 spfileprod.ora
-rw-r-----. 1 oracle oinstall 2048 Oct 26 19:18 orapwprodc
[oracle@localhost dbs]$ vi initprodc.ora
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
-rw-r-----. 1 oracle oinstall 2048 Oct 26 19:18 orapwprodc
-rw-r--r--. 1 oracle oinstall   17 Oct 26 19:20 initprodc.ora
[oracle@localhost dbs]$ vi /etc/oratab
[oracle@localhost dbs]$ . oraenv
ORACLE_SID = [oracle] ? prodc
The Oracle base has been set to /u01/app/oracle
[oracle@localhost dbs]$ netmgr
[oracle@localhost dbs]$ tnsping prod

TNS Ping Utility for Linux: Version 19.0.0.0.0 - Production on 26-OCT-2025 19:25:23

Copyright (c) 1997, 2019, Oracle.  All rights reserved.

Used parameter files:


Used TNSNAMES adapter to resolve the alias
Attempting to contact (DESCRIPTION = (ADDRESS_LIST = (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.31.98)(PORT =              1521))) (CONNECT_DATA = (SERVICE_NAME = prod)))
OK (30 msec)
[oracle@localhost dbs]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sun Oct 26 19:26:03 2025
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
[oracle@localhost dbs]$ rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Sun Oct 26 19:32:23 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (not mounted)

RMAN> !

RMAN-00571: ===========================================================
RMAN-00569: =============== ERROR MESSAGE STACK FOLLOWS ===============
RMAN-00571: ===========================================================
RMAN-00558: error encountered while parsing input commands
RMAN-01006: error signaled during parse
RMAN-02001: unrecognized punctuation symbol "!"

RMAN> exit


Recovery Manager complete.
[oracle@localhost dbs]$ rman target sys/oracle@prod

Recovery Manager: Release 19.0.0.0.0 - Production on Sun Oct 26 19:33:17 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=627048092)

RMAN> connect auxiliary sys/oracle

connected to auxiliary database: PROD (not mounted)

RMAN>   RUN {
    DUPLICATE DATABASE TO prodc FROM ACTIVE DATABASE
    SPFILE
    PARAMETER_VALUE_CONVERT('prod','prodc')
    SET DB_FILE_NAME_CONVERT='/u01/app/oracle/oradata/PROD/','/u01/app/oracle/oradata/PRODC/'
    SET LOG_FILE_NAME_CONVERT='/u01/app/oracle/oradata/PROD/','/u01/app/oracle/oradata/PRODC/'
    SET CONTROL_FILES='/u01/app/oracle/oradata/PRODC/control01.ctl','/u01/app/oracle/fast_recovery_area/PRODC/             control02.ctl'
    SET DB_NAME ='prodc'
    NOFILENAMECHECK;
}2> 3> 4> 5> 6> 7> 8> 9> 10>

Starting Duplicate Db at 26-OCT-25
using target database control file instead of recovery catalog
allocated channel: ORA_AUX_DISK_1
channel ORA_AUX_DISK_1: SID=35 device type=DISK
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

sql statement: alter system set  db_file_name_convert =  ''/u01/app/oracle/oradata/PROD/'', ''/u01/app/oracle/oradata/PRODC/'' comment= '''' scope=spfile

sql statement: alter system set  LOG_FILE_NAME_CONVERT =  ''/u01/app/oracle/oradata/PROD/'', ''/u01/app/oracle/oradata/PRODC/'' comment= '''' scope=spfile

sql statement: alter system set  CONTROL_FILES =  ''/u01/app/oracle/oradata/PRODC/control01.ctl'', ''/u01/app/oracle/fast_recovery_area/PRODC/control02.ctl'' comment= '''' scope=spfile

sql statement: alter system set  db_name =  ''prodc'' comment= '''' scope=spfile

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

Total System Global Area    1526722880 bytes

Fixed Size                     8896832 bytes
Variable Size                889192448 bytes
Database Buffers             620756992 bytes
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
RMAN-05158: WARNING: auxiliary (logfile) file name /u01/log/redo01a.log conflicts with a file used by the target database
RMAN-05158: WARNING: auxiliary (logfile) file name /u01/log/redo02a.log conflicts with a file used by the target database
RMAN-05158: WARNING: auxiliary (logfile) file name /u01/log/redo03a.log conflicts with a file used by the target database
RMAN-05158: WARNING: auxiliary (logfile) file name /u01/log/redo04a.log conflicts with a file used by the target database

contents of Memory Script:
{
   set newname for datafile  1 to
 "/u01/app/oracle/oradata/PRODC/system01.dbf";
   set newname for datafile  3 to
 "/u01/app/oracle/oradata/PRODC/sysaux01.dbf";
   set newname for datafile  4 to
 "/u01/app/oracle/oradata/PRODC/undotbs01.dbf";
   set newname for datafile  7 to
 "/u01/app/oracle/oradata/PRODC/users01.dbf";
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

Starting restore at 26-OCT-25
using channel ORA_AUX_DISK_1

channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00001 to /u01/app/oracle/oradata/PRODC/system01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:35
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00003 to /u01/app/oracle/oradata/PRODC/sysaux01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:25
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00004 to /u01/app/oracle/oradata/PRODC/undotbs01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:25
channel ORA_AUX_DISK_1: starting datafile backup set restore
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_AUX_DISK_1: restoring datafile 00007 to /u01/app/oracle/oradata/PRODC/users01.dbf
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:02
Finished restore at 26-OCT-25

sql statement: alter system archive log current
current log archived

contents of Memory Script:
{
   restore clone force from service  'prod'
           archivelog from scn  2516191;
   switch clone datafile all;
}
executing Memory Script

Starting restore at 26-OCT-25
using channel ORA_AUX_DISK_1

channel ORA_AUX_DISK_1: starting archived log restore to default destination
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: restoring archived log
archived log thread=1 sequence=22
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
channel ORA_AUX_DISK_1: starting archived log restore to default destination
channel ORA_AUX_DISK_1: using network backup set from service prod
channel ORA_AUX_DISK_1: restoring archived log
archived log thread=1 sequence=23
channel ORA_AUX_DISK_1: restore complete, elapsed time: 00:00:01
Finished restore at 26-OCT-25

datafile 1 switched to datafile copy
input datafile copy RECID=5 STAMP=1215546171 file name=/u01/app/oracle/oradata/PRODC/system01.dbf
datafile 3 switched to datafile copy
input datafile copy RECID=6 STAMP=1215546172 file name=/u01/app/oracle/oradata/PRODC/sysaux01.dbf
datafile 4 switched to datafile copy
input datafile copy RECID=7 STAMP=1215546172 file name=/u01/app/oracle/oradata/PRODC/undotbs01.dbf
datafile 7 switched to datafile copy
input datafile copy RECID=8 STAMP=1215546172 file name=/u01/app/oracle/oradata/PRODC/users01.dbf

contents of Memory Script:
{
   set until scn  2516379;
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

archived log for thread 1 with sequence 22 is already on disk as file /u01/app/oracle/fast_recovery_area/PRODC/archivelog/2025_10_26/o1_mf_1_22_nhwc31fx_.arc
archived log for thread 1 with sequence 23 is already on disk as file /u01/app/oracle/fast_recovery_area/PRODC/archivelog/2025_10_26/o1_mf_1_23_nhwc32kk_.arc
archived log file name=/u01/app/oracle/fast_recovery_area/PRODC/archivelog/2025_10_26/o1_mf_1_22_nhwc31fx_.arc thread=1 sequence=22
archived log file name=/u01/app/oracle/fast_recovery_area/PRODC/archivelog/2025_10_26/o1_mf_1_23_nhwc32kk_.arc thread=1 sequence=23
media recovery complete, elapsed time: 00:00:00
Finished recover at 26-OCT-25

contents of Memory Script:
{
   delete clone force archivelog all;
}
executing Memory Script

released channel: ORA_AUX_DISK_1
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=85 device type=DISK
deleted archived log
archived log file name=/u01/app/oracle/fast_recovery_area/PRODC/archivelog/2025_10_26/o1_mf_1_22_nhwc31fx_.arc RECID=1 STAMP=1215546169
deleted archived log
archived log file name=/u01/app/oracle/fast_recovery_area/PRODC/archivelog/2025_10_26/o1_mf_1_23_nhwc32kk_.arc RECID=2 STAMP=1215546170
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
 ''PRODC'' comment=
 ''Reset to original value by RMAN'' scope=spfile";
   sql clone "alter system reset  db_unique_name scope=spfile";
}
executing Memory Script

sql statement: alter system set  db_name =  ''PRODC'' comment= ''Reset to original value by RMAN'' scope=spfile

sql statement: alter system reset  db_unique_name scope=spfile
Oracle instance started

Total System Global Area    1526722880 bytes

Fixed Size                     8896832 bytes
Variable Size                889192448 bytes
Database Buffers             620756992 bytes
Redo Buffers                   7876608 bytes
sql statement: CREATE CONTROLFILE REUSE SET DATABASE "PRODC" RESETLOGS ARCHIVELOG
  MAXLOGFILES     16
  MAXLOGMEMBERS      3
  MAXDATAFILES      100
  MAXINSTANCES     8
  MAXLOGHISTORY      292
 LOGFILE
  GROUP     1 ( '/u01/log/redo01a.log', '/u01/app/oracle/oradata/PRODC/redo01.log' ) SIZE 200 M  REUSE,
  GROUP     2 ( '/u01/log/redo02a.log', '/u01/app/oracle/oradata/PRODC/redo02.log' ) SIZE 200 M  REUSE,
  GROUP     3 ( '/u01/log/redo03a.log', '/u01/app/oracle/oradata/PRODC/redo03.log' ) SIZE 200 M  REUSE,
  GROUP     4 ( '/u01/app/oracle/oradata/PRODC/redo04.log', '/u01/log/redo04a.log' ) SIZE 25 M  REUSE
 DATAFILE
  '/u01/app/oracle/oradata/PRODC/system01.dbf'
 CHARACTER SET AL32UTF8


contents of Memory Script:
{
   set newname for tempfile  1 to
 "/u01/app/oracle/oradata/PRODC/temp01.dbf";
   switch clone tempfile all;
   catalog clone datafilecopy  "/u01/app/oracle/oradata/PRODC/sysaux01.dbf",
 "/u01/app/oracle/oradata/PRODC/undotbs01.dbf",
 "/u01/app/oracle/oradata/PRODC/users01.dbf";
   switch clone datafile all;
}
executing Memory Script

executing command: SET NEWNAME

renamed tempfile 1 to /u01/app/oracle/oradata/PRODC/temp01.dbf in control file

cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/PRODC/sysaux01.dbf RECID=1 STAMP=1215546200
cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/PRODC/undotbs01.dbf RECID=2 STAMP=1215546200
cataloged datafile copy
datafile copy file name=/u01/app/oracle/oradata/PRODC/users01.dbf RECID=3 STAMP=1215546200

datafile 3 switched to datafile copy
input datafile copy RECID=1 STAMP=1215546200 file name=/u01/app/oracle/oradata/PRODC/sysaux01.dbf
datafile 4 switched to datafile copy
input datafile copy RECID=2 STAMP=1215546200 file name=/u01/app/oracle/oradata/PRODC/undotbs01.dbf
datafile 7 switched to datafile copy
input datafile copy RECID=3 STAMP=1215546200 file name=/u01/app/oracle/oradata/PRODC/users01.dbf

contents of Memory Script:
{
   Alter clone database open resetlogs;
}
executing Memory Script

RMAN-00571: ===========================================================
RMAN-00569: =============== ERROR MESSAGE STACK FOLLOWS ===============
RMAN-00571: ===========================================================
RMAN-03002: failure of Duplicate Db command at 10/26/2025 19:43:23
RMAN-05501: aborting duplication of target database
RMAN-03015: error occurred in stored script Memory Script
RMAN-06136: Oracle error from auxiliary database: ORA-00344: unable to re-create online log '/u01/log/redo01a.log'
ORA-27040: file create error, unable to create file
Linux-x86_64 Error: 2: No such file or directory
Additional informatioN

