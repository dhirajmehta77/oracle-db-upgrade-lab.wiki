#  Oracle Database Upgrade – Complete Overview

`Upgrading from Oracle Database 12c to Oracle Database 19c`

* An Oracle upgrade means moving your existing database to a higher Oracle version while keeping the same datafiles. The ORACLE_HOME changes, but the database files remain the same.

# Upgradation can we done via various way :- 

* AutoUpgrade Tool (Recommended for 19c and Above)
  * Pre-checks automatically (Fully automated)
  * Supports multiple databases
  * Fixes issues
  * Upgrades database
  * Handles restart
  * Handles timezone upgrade
  * Creates restore point
  * Can run in analyze mode first
  * Performs prechecks + upgrade + postupgrade automatically
Oracle strongly recommends this for modern upgrades.

* DBUA (Database Upgrade Assistant)
  * GUI-based tool
  * Easier for beginners
  * Automatically performs many checks

# An upgrade has three main phases :-   

1. Pre-Upgrade Phase (Precheck Phase) – Most Important   
2. Database Upgrade Phase
3. Post-Upgrade Phase


# I'm going to upgrade:-----

* Source DB (12cR1 / 12.2) → zoho
* 12c ORACLE_HOME → /u02/app/oracle/product/12.2.0/dbhome_1
* Target Version (19c) → corex
* 19c ORACLE_HOME → /u01/app/oracle/product/19.0.0/dbhome_1

<img width="758" height="502" alt="image" src="https://github.com/user-attachments/assets/4e168645-1c98-4ff2-957f-c30dccdbca2d" />


> I will use AutoUpgrade (recommended by Oracle).
> > `Oracle Database 19c AutoUpgrade utility`


# 1. Precheck Phase :------

* validate how many DB is there 
* Stop all databases except the one that needs to be upgraded
* Verify Current Database Version
* Validate Invalid Objects
* Purge Recyclebin
* Archive log must be ENABLED
* Confirm Source and Target Oracle Homes
* Verify Operating System Compatibility
* Create Upgrade Log Directory
* Flashback and FRA Validation (For GRP Creation)

## Step :- 1

###  validate how mant DB is there
###  we are going to upgrade `corex` DB 
<img width="835" height="63" alt="image" src="https://github.com/user-attachments/assets/c6c7e702-75ad-4076-9e16-34973c663880" />


###  Stop all databases except the one that needs to be upgraded
###  we can stop it by `srvctl stop database -d <dbname>`

## Step :- 2
###  Verify Current Database Version (12C)

<img width="920" height="196" alt="image" src="https://github.com/user-attachments/assets/c8c59f6c-a59c-4bd7-95e4-490bdcf7eb8b" />

## Step :- 3
###  Check for AutoUpgrade Tool (if not present, we need to download)

<img width="849" height="49" alt="image" src="https://github.com/user-attachments/assets/b2876c9d-9606-4a9b-a9f0-07bc0eb62149" />

## Step :- 4
###  we will create a table before upgradation and will check after upgradation is it exist or not 
<img width="507" height="43" alt="image" src="https://github.com/user-attachments/assets/3b76eed1-fd76-480a-a462-862eae9a9469" />
<img width="1182" height="193" alt="image" src="https://github.com/user-attachments/assets/b29a8122-3b64-4e69-a4a3-0f495cbba3e1" />
<img width="578" height="110" alt="image" src="https://github.com/user-attachments/assets/b3435b48-1ed3-499c-a7bf-a8648ad30074" />

## Step :- 5 
###  Recompile
###  Validate Invalid Objects

<img width="597" height="609" alt="image" src="https://github.com/user-attachments/assets/9cad3df9-e4ac-4886-8fd6-82b4ab0c2d47" />
<img width="623" height="623" alt="image" src="https://github.com/user-attachments/assets/56b2c04e-8d73-442e-9951-1557c14485f6" />

###  Invalid objects owned by SYS or SYSTEM should not be present. If any are found, they must be investigated and resolved prior to the database upgrade


## Step:- 6
###  we have to purge the Recyclebin coz if any object available in the recyclebin then during the upgradation it will fail 
###  Run twice (oracle recommended)

* <img width="506" height="150" alt="image" src="https://github.com/user-attachments/assets/ff51f111-a18f-4ca7-86dc-a4f466568d37" />

* <img width="549" height="103" alt="image" src="https://github.com/user-attachments/assets/ae30a49a-2c95-4a29-b5aa-3ff2931210ff" />

## Step :- 7
###  Archive log must be ENABLED
<img width="662" height="138" alt="image" src="https://github.com/user-attachments/assets/00adf5eb-76b2-4754-97f6-d0e4d99808bb" />

## Step :- 8
### Flashback and FRA Validation (For GRP Creation)
<img width="743" height="112" alt="image" src="https://github.com/user-attachments/assets/f0b12de9-1a3a-4ad7-bd07-43e16d1b2d2a" />

<img width="819" height="101" alt="image" src="https://github.com/user-attachments/assets/9034b266-6978-4c87-ad49-1e4bd1283802" />

## Step :- 9
###  Now we will check the datafiles of DB 
<img width="938" height="125" alt="image" src="https://github.com/user-attachments/assets/192eb4c8-bd3b-4724-971b-338b92f63be5" />

###  file system to file system 

## Step :- 10
###  To upgrade to 19c, the minimum required OS version is 7.7 or higher
<img width="556" height="400" alt="image" src="https://github.com/user-attachments/assets/2274656a-26d1-47de-8e82-44c3d6d7f7ab" />

## Step :- 11 
###  Now we will create a directory where all the upgradation logs will be kept 
<img width="729" height="115" alt="image" src="https://github.com/user-attachments/assets/61a9c109-040e-47d2-b293-7e6765d1291d" />

## Step :- 12
###  Before running script this server must be intact java version (minimum 1.8)
<img width="698" height="89" alt="image" src="https://github.com/user-attachments/assets/c02f7d5b-d01f-432b-ad3e-a7cfb44b6144" />

## Step :- 13
###  We should required a configuration file `sample_config.cfg` 
<img width="1204" height="65" alt="image" src="https://github.com/user-attachments/assets/9a6e56f9-f19b-4084-a6e5-724fdfe610c5" />
<img width="788" height="62" alt="image" src="https://github.com/user-attachments/assets/08e6c559-5342-4913-a420-583c22beaa58" />

###  we can change the name with the db name for our Convenience
<img width="847" height="26" alt="image" src="https://github.com/user-attachments/assets/8250bd59-68d4-4e70-8b80-b662dc9ac84c" />

## Step :- 14
###  Edit the sample config file 
<img width="644" height="26" alt="image" src="https://github.com/user-attachments/assets/58150184-e975-4e10-afb4-7ce533894d8c" />
<img width="576" height="639" alt="image" src="https://github.com/user-attachments/assets/573959ad-5825-411f-be90-3d879c9485b5" />


## Step :- 15
###  Make sure database should be up and running, then run the analyze mode from upgrade_to_19c directory location

# 2. Database Upgrade Phase

## **ANALYZE MODE**
<img width="1305" height="292" alt="image" src="https://github.com/user-attachments/assets/1620dc10-be7a-4e9b-92fb-243ebafc3c2b" />

###  if any error happen it will show here....
<img width="730" height="364" alt="image" src="https://github.com/user-attachments/assets/a466af29-5e83-4ab3-82d7-78800e5344b0" />



## **FIXUPS MODE(Optional but Recommended)**
<img width="1303" height="258" alt="image" src="https://github.com/user-attachments/assets/4a4f7eb6-c2ec-4df6-b4ca-7bc806663087" />
<img width="950" height="126" alt="image" src="https://github.com/user-attachments/assets/f8d12539-b2fa-4d74-8c39-9bb2ee8a2f1f" />
<img width="890" height="164" alt="image" src="https://github.com/user-attachments/assets/79960aec-aebd-4476-a525-0a0da09458ed" />



## **DEPLOY (Actual Upgrade)**
<img width="705" height="274" alt="image" src="https://github.com/user-attachments/assets/4fd50123-724b-4eaf-a102-2b56e55373d7" />

<img width="1320" height="488" alt="image" src="https://github.com/user-attachments/assets/fee2bd1e-7e02-4b11-ae59-28d6cff56bde" />

### _While performing DEPLOY MODE i got an error because there is not required space available on my disk so i increased the disk size by adding 1 more disk of (+20GB)_



## Add Disk 

* <img width="1284" height="143" alt="image" src="https://github.com/user-attachments/assets/5b49d923-d29a-4712-8a70-39a19b3ad898" />

* <img width="535" height="61" alt="image" src="https://github.com/user-attachments/assets/bfc503c0-9aff-4e5a-a3eb-da8ca62e66a0" />

* <img width="707" height="435" alt="image" src="https://github.com/user-attachments/assets/47d9635f-afda-44ce-b1d3-d76c1bda4b9b" />

* <img width="572" height="65" alt="image" src="https://github.com/user-attachments/assets/c78ffd90-0f07-4ea6-8c59-2971f0576efa" />

* <img width="557" height="127" alt="image" src="https://github.com/user-attachments/assets/a86d504e-0d95-41e5-8feb-46ab547603b7" />

* <img width="1087" height="505" alt="image" src="https://github.com/user-attachments/assets/7fb6d02c-950b-42c8-b117-175e0d07938b" />

* <img width="817" height="632" alt="image" src="https://github.com/user-attachments/assets/e3be526b-9f39-4e16-8b45-b681f183fd2c" />

### Now we will start again in DEPLOY MODE

* <img width="1307" height="277" alt="image" src="https://github.com/user-attachments/assets/030ab3ca-48f8-4c3c-a5fc-05544dbdd646" />

* <img width="833" height="155" alt="image" src="https://github.com/user-attachments/assets/365399d9-7057-47af-a289-bfc290094820" />

* <img width="1309" height="522" alt="image" src="https://github.com/user-attachments/assets/b58c3e8b-2711-4b1f-8350-a4647d597242" />

* <img width="1303" height="371" alt="image" src="https://github.com/user-attachments/assets/bb4513c8-7c8d-4322-8c12-5f33a55cb9be" />

* <img width="960" height="199" alt="image" src="https://github.com/user-attachments/assets/6a0323fa-92c4-44a7-97cc-888ab0d05342" />

* <img width="996" height="116" alt="image" src="https://github.com/user-attachments/assets/05461453-521a-444f-b606-e57e01f6bcc5" />

### The real database upgrade job finished

# 3. Post-Upgrade Phase

* Recompile Invalid Objects
* Gather Dictionary Statistics
* Check the timezone
* Check the database version and mode
* Drop Guaranteed Restore Point
* Set the compatibility parameter to spfile
* Bounce the database to set compatibility

## Step :- 1 
### Recompile Invalid Objects

<img width="846" height="613" alt="image" src="https://github.com/user-attachments/assets/a412deac-909b-45c8-ab8b-83cdcaf7fe4f" />

<img width="807" height="578" alt="image" src="https://github.com/user-attachments/assets/ac81d0e6-6492-4e41-9e00-450b9e9b3ff6" />


## Step :- 2 
###  Gather Dictionary Statistics

<img width="692" height="109" alt="image" src="https://github.com/user-attachments/assets/df12d3f2-338c-42bb-8a17-98f5634ecbaf" />

## Step :- 3 
###  Check the timezone

<img width="714" height="109" alt="image" src="https://github.com/user-attachments/assets/b2c936f7-8382-40fc-adae-765c4da0b7f6" />

###  if current timezone and latest timezone is  different then the current timezone need to be updated mannualy 

## Step :- 4
###  Check the database version and mode

<img width="877" height="145" alt="image" src="https://github.com/user-attachments/assets/987409d5-0f4a-4029-837f-11a506cce557" />

## Step :- 5 
###  Drop Guaranteed Restore Point
###  The database has been upgraded to 19c, but compatibility remains at 12.1.0.2.0 pending application team confirmation. A restore point is available to roll back if needed.

* <img width="1277" height="114" alt="image" src="https://github.com/user-attachments/assets/eaa85bcc-d1af-4c5c-a171-e9dea2e760e1" />


* <img width="672" height="77" alt="image" src="https://github.com/user-attachments/assets/449fe170-e2aa-439b-ac7f-c220f5da8574" />


* <img width="506" height="94" alt="image" src="https://github.com/user-attachments/assets/a766583c-b99f-42e3-9643-433c2d5398de" />

## Step :- 6 
###  Set the compatibility parameter to spfile

<img width="1018" height="278" alt="image" src="https://github.com/user-attachments/assets/e950f59a-8880-431e-a9e5-39168d5e51f5" />

## Step :- 7 
###  Bounce the database to set compatibility

<img width="878" height="426" alt="image" src="https://github.com/user-attachments/assets/7f2c9f77-4075-4d29-ba9f-70c0bd8ada5f" />


### Finally the DATBASE has been upgraded-------------------------









            