# Part 2 - Installation

> [!NOTE]
> - In this walkthrough, the VM hostname is `demo.symbolthree.com`, and instance name is `TST`.
> - Default passwords are used:
>   - Database: apps/apps, system/manager
>   - Weblogic Server: weblogic/Welcome1
   
- Open Powershell and run `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned`
 
- Now you can run start the installation
  ```
  cd D:\STAGE\startCD\Disk1\rapidwiz
  rapidwiz.cmd
  ```  
![rapidwiz](https://github.com/symbolthree/oracle-ebs-install/blob/main/pic/rapidwiz-01.png?raw=true)

- Database Node Configuration
  - Database Type = Fresh Database

![rapidwiz](https://github.com/symbolthree/oracle-ebs-install/blob/main/pic/rapidwiz-02.png?raw=true)

- Internationalization setting
  - Database character set = AL32UTF8

![rapidwiz](https://github.com/symbolthree/oracle-ebs-install/blob/main/pic/rapidwiz-03.png?raw=true)

- Primary Application Nodes Configuration
  - UNIX Toolkit directory = `C:\cygwin64\bin`
  - Visual Studio directory = `C:\VS2008\VC`

![rapidwiz](https://github.com/symbolthree/oracle-ebs-install/blob/main/pic/rapidwiz-04.png?raw=true)

- Application User Information
  - WLS Admin Password = `Welcome1`
  - Apps OS User Password = password of Administrator

![rapidwiz](https://github.com/symbolthree/oracle-ebs-install/blob/main/pic/rapidwiz-05.png?raw=true) 

- Validation System Configuration
  - Manually restart Windows Service `Server`
  - Ignore the error `Database Pre-install Checks` (or you can retry the validation)

![rapidwiz](https://github.com/symbolthree/oracle-ebs-install/blob/main/pic/rapidwiz-06.png?raw=true)   

- Continuie the installation process, and it runs ~2hr to finish.

##  Post-Installation
>[!WARNING]
> Unlike typical EBS 12.2 production systems, this instance use `SINGLE FILE SYSTEM`, rather then dual filesystem. All patches are applied in either `hotpatch` or `downtime` mode. Pataches are applied directly to the RUN filesystem. We don't do the `fs_clone` at all. 

- Shutdown  all app server services
  - Start the fs1 profile: `C:\oracle\TST\fs1\EBSapps\appl\envshellTST_demo.cmd`
  - Run `%ADMIN_SCRIPTS_HOME%\adstpall.cmd`
  ```
  C:\oracle\TST\fs1\inst\apps\TST_demo\admin\scripts>adstpall.cmd
  ECHO is off.
  ECHO is off.
  Sat 10/24/2015 05:54 PM
  ECHO is off.
  ECHO is off.
  Enter the APPS Username/Password: apps/apps
  Enter the WebLogic Admin password: Welcome1
  ...
  ```

- Apply Consolidated Seed Table Upgrade Patch
  - Copy unzip patch `26787701` to `%PATCH_TOP%`
  - Run `%ADMIN_SCRIPTS_HOME%\adadminsrvctl.cmd start` to start up Node Manager and Weblogic server.
  - Apply the patach in hotpatch mode `adop phase=apply patches=26787701 hotpatch=yes`

- Update Database to version 12.1.0.2.220719 (33883271)
  - Change the db init file `C:\oracle\TST\12.1.0\database\initTST.ora`
    ```
    #optimizer_adaptive_features = FALSE #MP  <-- comment out this line
    optimizer_adaptive_plans=false    
    _disable_actualization_for_grant=true
    ```
  - Unzip the latest OPatch 6880880 `p6880880_121010_MSWIN-x86-64.zip` to `%ORACLE_HOME%` (C:\oracle\TST\12.1.0)
  - set `PATH=%ORACLE_HOME%\OPatch;%PATH%`
  - opatch rollback -id 20476776
  - Shutdown the database
    - net stop vmtools (if using VMWare)
    - net stop COMSysApp
    - net stop MSDTC
  - Unzip patch `p33883271_121020_MSWIN-x86-64.zip`, and apply opatch
    ```
    D:\patch\p33883271_121020_MSWIN-x86-64\33883271>opatch apply
    Oracle Interim Patch Installer version 12.2.0.1.47
    Copyright (c) 2015, Oracle Corporation.  All rights reserved.

    Oracle Home       : C:\oracle\TST\12.1.0
    Central Inventory : C:\Program Files\Oracle\Inventory
      from           :
    OPatch version    : 12.2.0.1.47
    OUI version       : 12.1.0.2.0
    Log file location : C:\oracle\TST\12.1.0\cfgtoollogs\opatch\opatch2015-10-24_18-56-31PM_1.log

    Verifying environment and performing prerequisite checks...
    OPatch continues with these patches:   33883271

    Do you want to proceed? [y|n]
    y
    User Responded with: Y
    All checks passed.

    Please shutdown Oracle instances running out of this ORACLE_HOME on the local system.
    (Oracle Home = 'C:\oracle\TST\12.1.0')

    Is the local system ready for patching? [y|n]
    Y
    User Responded with: Y
    ...
    Patching component oracle.rdbms.deconfig, 12.1.0.2.0...
    Patching component oracle.ordim.client, 12.1.0.2.0...
    Patch 33883271 successfully applied.
    Sub-set patch [21551086] has become inactive due to the application of a super-set patch [33883271].
    Sub-set patch [18966843] has become inactive due to the application of a super-set patch [33883271].
    Sub-set patch [20123899] has become inactive due to the application of a super-set patch [33883271].
    Please refer to Doc ID 2161861.1 for any possible further required actions.
    Log file location: C:\oracle\TST\12.1.0\cfgtoollogs\opatch\opatch2015-10-24_18-56-31PM_1.log

    OPatch succeeded.
    ```

  - Startup the database, and finish this patch by applying the datapatch   
    ```
    set ORACLE_SID=TST
    datapatch -verbose
    ```

# Part 3 - Apply Latest AD and TXK Patch
- Unzip patch `37197085` to $PATCH_TOP. Copy the `adgrants.sql` from this patch to database side.
  ```
  copy C:\oracle\TST\fs_ne\EBSapps\patch\37197085\admin\adgrants.sql C:\oracle\TST\12.1.0\appsutil\admin
  cd C:\oracle\TST\12.1.0\appsutil\admin
  sqlplus / as sysdba @adgrants.sql apps
  ```
- Run SQL to reset the account `EBS_SYSTEM`:
  ```
  sqlplus / as sysdba
  ALTER USER EBS_SYSTEM ACCOUNT UNLOCK;
  ALTER USER EBS_SYSTEM IDENTIFIED BY MANAGER;
  ```

- Copy `adlibout.sh` from this patch to `AD_TOP`
  - `copy C:\oracle\TST\fs_ne\EBSapps\patch\37197085\ad\bin\adlibout.sh %AD_TOP%\bin`

- Unzip patch `37606136`, and run `copyOraLIB.cmd`:
  ```
  D:\patch\37606136>copyOraLIB.cmd
  Enter database SID: TST
  Enter RUN APPL_TOP: C:\oracle\TST\fs1\EBSapps\appl
  ECHO is off.
  ECHO is off.
  Sat 10/24/2015 08:51 PM
  ECHO is off.
  ECHO is off.
  Setting environment for using Microsoft Visual Studio 2008 x86 tools.
  APPSORA.cmd exiting with status 0
  Copying to RUN FS....
  command : xcopy /c /d /i /q /y D:\patch\37606136\orancrypt10.lib C:\oracle\TST\fs1\EBSapps\10.1.2\lib
  1 File(s) copied
  END
  ```
- unzip MTCC patch 17537119 to anywhere and run the `checkMTPatch.cmd` and `checkDBPatch.cmd`

- Now you can appy the AD patch R12.AD.C.DELTA.17 (37197085)
  ```
  %ADMIN_SCRIPTS_HOME%\adadminsrvctl.cmd start
  adop phase=apply patches=37197085 hotpatch=yes
  ```
- If you see the error message at the end:
  ```
  Running cutover actions for the patches being applied.
      Creating workers to process cutover DDL in parallel
      Log:<Log_Location>/cutover.log
      [UNEXPECTED]Error occurred in CUTOVER.
      [UNEXPECTED]Apply phase has failed.
  ```
    - Open a new profile (it has updated by the patch already), then re-apply the patch by running:  
      > `adop phase=apply patches=37197085 hotpatch=yes options=forceapply,nocopyportion`.  
      - This time, the password is masked when you type it, rather than plain text before.
    - Ignore the error about adworker error with `MSVCR90.dll`

- Shutdown Weblogic server and Node Manager 
   > `%ADMIN_SCRIPTS_HOME%\adadminsrvctl.cmd stop`.
 
- Unzip patch `37204510` to `%PATCH_TOP%`, then apply this TXK Patch:
   > `adop phase=apply patches=37204510 hotpatch=yes`

- Sync the appsutil files from APPS tier to DB Tier
  ```
  perl %AD_TOP%\bin\admkappsutil.pl`
  unzip -o C:\oracle\TST\fs1\inst\apps\TST_demo\admin\out\appsutil.zip -d C:\oracle\TST\12.1.0
  ```
- Edit template
  ```
  mkdir %ORACLE_HOME%\appsutil\template\custom

  copy %ORACLE_HOME%\appsutil\template\afinit_db121.ora ^
  %ORACLE_HOME%\appsutil\template\custom\afinit_db121.ora

  copy %ORACLE_HOME%\appsutil\template\afinit_db121RAC.ora ^
  %ORACLE_HOME%\appsutil\template\custom\afinit_db121RAC.ora
  ```
- Edit `%ORACLE_HOME%\appsutil\template\custom\afinit_db121.ora` and `afinit_db121RAC.ora` 
    - replace `optimizer_adaptive_features=false`  to `optimizer_adaptive_plans=false` 

- Run adconfig in DB Tier 
  ```
  cd C:\oracle\TST\12.1.0\appsutil\bin
  adconfig.cmd contextfile=C:\oracle\TST\12.1.0\appsutil\TST_demo.xml
  ```  
- Shutdown database and restart Windows. Start up the EBS again and check.

- Now you have a working EBS 12.2.0 system and latest AD and TXK patch. However at this moment you can only Internet Explorer in Windows 2008 server to open any Form. We'll continue the upgrade in the next part.

