## Installation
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

