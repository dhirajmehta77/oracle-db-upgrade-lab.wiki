# Upgradation
* Upgradation is the process of enhancing software to a higher version while keeping the same data and structure intact. 

## it can be categorized into 2 parts :-

## Hardware upgradation 
* it is deal by 
  * os team 
  * storage team
  * application team 
  * DB team

## Software upgradation 
* Oracle software upgradation means upgrading the Oracle binaries (ORACLE_HOME) to a higher version — for example:

From
  
   Oracle Database 12c
 
to
 
   Oracle Database 19c

* 11g/12c ------ 30 - 40 %  ( still using in production )

* 19c ------- 70 - 80 %  ( already upgraded )

# Why we Upgrade from 12c to 19c?

* Oracle 12c has limited support, while 19c is the stable long-term supported release. ( till 2030+ )
* if `11g` get crashed after 2019 we are unable to recover then we will upgrade the DB in `19c` for the long time support 


For example :-------

* Datafile gets corrupted
* Instance not starting
  * DB is down ---------- P1 issue 
    * DBA ------ failed 
    * senior DBA ------ failed 
    * Architech ------- failed 

* if everyone unable to resolve the issue then we will approch to oracle support for getting the support from oracle the company used to pay huge amount.

through :-----------
  * metalink
  * phone call

# Difference between upgradation and migration :----
### UPGRADATION :- You're doing upgradation in same server and only you're upgrading softwer version 
* same server 
* same OS 
* same Hardware 
  * When everything is same type, it is called Homogeneous.

### MIGRATION :- migration means moving the database to a new server, OS, or platform (version may or may not change).
* Server changes
* OS may change
* Hardware may change
* Version may also change
   * When things are different type, it is called Heterogeneous.

 
<pre>
UPGRADATION (Only Version Change)
------------------------------------------------
Same Server | Same OS | Same Hardware
Same Database
        |
        v
   12c  --------->  19c
   (Only software version changes)



MIGRATION (Environment Change)
------------------------------------------------
Old Server (Linux)
12c Database
        |
        |  Data Move
        v
New Server / New OS / Cloud
19c Database
(Server / OS / Location changes)
</pre>


# Upgradation can be done via various way :-  

*  For upgrading our Database we should have some 19c Binary once binaries is installed in our server then we are good to upgrade this Database to 19c 

### 1. AutoUpgrade Utility (Recommended in 19c)

* AutoUpgrade is a command-line utility that automates pre-checks, upgrade, and post-upgrade steps in a single proces
* It is a Java utility:-

`$ORACLE_HOME/rdbms/admin/autoupgrade.jar`

### 2. DBUA (Database Upgrade Assistant)

* GUI based method
* Easy and recommended for beginners
* Performs pre-checks automatically
* Suitable for standalone servers

> If the upgrade process fails during a DBUA upgrade, rolling back to the previous version can be difficult unless a proper backup or restore point was created beforehand.















