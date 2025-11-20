## About
- Cloning is a standard process of duplicating the EBS instance and transfering it to another physical machine. So we can make a copy of the production environment to create another environment for testing or development. This cloning process has been introduced since 11i, so it is a very mature process and the steps are well-refined and optimized.
- Now in 2025, all servers are virtual, and the OS is installed in VM. The `cloning` can be just making a copy of the VM, then changing the hostname and IP of the OS.  The EBS instance will not work right away because the settings are locked with OS hostname and database name.  So you still need to run the configuration scripts providedd in the cloning process.
- After Part 7, the system is EBS 12.2.15 with single filesystem in Windows 2019 Server. Before creating a clone, one must finish all the prereq steps.
## Preclone
### DB Side
- Unzip the ETCC patch file `p17537119_R12_GENERIC.zip` to `%ORACLE_HOME%\appsutil`. Rename the folder `17537119` to `etcc`.
- Start Database and listener. Run the preclone process:
  ```
  cd %ORACLE_HOME%\appsutil\scripts\TST_demo
  perl adpreclone -dbTier
  ```
### App Server Side
- Backup and remove C:\oracle\TST\fs1\FMW_Home\patch33 folder
- Edit `C:\oracle\TST\fs1\FMW_Home\oracle_common\bin\copyConfig.cmd`. Find the line `:invokeCloningClient`, then change this line to use 64bit JRE instead:
  ```
  from 
  "%JRE_DIR%\bin\java.exe" %T2P_JAVA_OPTIONS% -jar "%COMMON_HOME%\jlib\cloningclient.jar" createClone -script copyConfig %ARGS%
  to
  "%AF_JRE_TOP%\bin\java.exe" %T2P_JAVA_OPTIONS% -jar "%COMMON_HOME%\jlib\cloningclient.jar" createClone -script copyConfig %ARGS%
  ```
- Start the Node server and Weblogic server, then run the preclone script:
  ```
  cd %ADMIN_SCRIPTS_HOME%
  adadminsrvctl.cmd start
  perl adpreclone.pl appsTier
  ```
- When both preclone script on DB and APPS side have done, you can shutdown all services, and shutdown the system for cloning.

## Clone VM and Cleanup
- Make a copy of the VM.  Start it up, change the hostname and IP.
- Cleanup files and registry
  ```
  (powershell)
  Remove-Item -Path "C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Oracle*" -Recurse -Force
  Remove-Item -Path "C:\Users\Administrator\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Oracle*" -Recurse -Force
  Remove-Item -Path "C:\Users\Administrator\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Strategic Network*"  -Recurse -Force
  Remove-Item -Path "C:\Program Files\Oracle" -Recurse -Force
  Remove-Item -Path "C:\Program Files (x86)\Oracle" -Recurse -Force

  Remove-Item -Path "HKLM:\SOFTWARE\ORACLE" -Recurse -Force
  Remove-Item -Path "HKLM:\SOFTWARE\WOW6432Node\ORACLE" -Recurse -Force
  Remove-Item -Path "HKLM:\SOFTWARE\WOW6432Node\Apache Group" -Recurse -Force
 ```
- Remove all EBS-related services:
  ```
  SET HOST=demo
  SET SID=TST
  sc delete "Oracle Fulfillment Server %SID%_%HOST%_fs1"
  sc delete "Oracle NodeManager Service for %SID%_%HOST%_fs1"
  sc delete "Oracle Process Manager for %SID%_%HOST%_fs1"
  sc delete "Oracle wlslsnr Service for %SID%_%HOST%_fs1"
  sc delete "OracleConcMgr%SID%_%HOST%_fs1"
  sc delete "OracleJobScheduler%SID%"
  sc delete "Oracle%SID%_%HOST%_fs1_TOOLSProcessManager"
  sc delete "Oracle%SID%_%HOST%_fs1_TOOLSTNSListenerAPPS_%SID%"
  sc delete "Oracle%SID%_%HOST%_fs1_TOOLSASControl"
  sc delete OracleVssWriter%SID%
  sc delete OracleService%SID%
  sc delete OracleRemExecServiceV2
  sc delete Oracle%SID%_db121_RDBMSTNSListener%SID%
  ```
- System variables: reset `PATH`, remove `PER5LIB`
- Restart the system

## Config Clone

> [!NOTE]
> The original hostname is `demo`, and changed to `gold`
> The original database name is `TST`, and it will be changed to `R122`

- Change folder name to the new name (which is the instance name) 
 > MOVE C:\oracle\TST C:\oracle\R122

### DB Side
- Open a normal command prompt and run the `adcfgclone` script:

  ```
  set SID=R122 (new instance name) 
  set PERL5LIB=C:\oracle\%SID%\12.1.0\perl\lib;C:\oracle\%SID%\12.1.0\perl\site\lib;C:\oracle\%SID%\12.1.0\appsutil\perl
  set PERLBIN=C:\oracle\%SID%\12.1.0\perl\bin\
  set Path=C:\oracle\%SID%\12.1.0\perl\bin;C:\oracle\%SID%\12.1.0\bin;C:\oracle\%SID%\12.1.0\appsutil\jre\bin;%PATH%

  cd C:\oracle\%SID%\12.1.0\appsutil\clone\bin
  C:\oracle\R122\12.1.0\appsutil\clone\bin>perl adcfgclone.pl dbTier
  ```


