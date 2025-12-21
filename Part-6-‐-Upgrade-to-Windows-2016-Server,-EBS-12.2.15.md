- Upgrade Windows Serve 2012 server to Windows 2016 server is again very straight forward. Just mount the ISO image and run the setup from Windows GUI.
  - Select `Windows Server 2016 Standard (Desktop Experience)`
  - Select `Keep personal files and apps`

![server-2016-install-01](https://github.com/symbolthree/oracle-ebs-install/blob/main/pic/server-2016-install-01.png)
![server-2016-install-02](https://github.com/symbolthree/oracle-ebs-install/blob/main/pic/server-2016-install-02.png)

- Afer the OS is successfully upgraded, relink all executables to ensure all binaries are linked properly in the new OS.
  Run `adadmin -> 2. Maintain Applications Files and Registry menu ->  1. Relink Applications programs`.  Then select `all` products for linking.

- Upgrade the Java VM in database by applying DB Patch `34185253` - Oracle JavaVM Component 12.1.0.2.220719 on Windows
  ```
  set PATH=%ORACLE_HOME%\OPatch;%PATH%
  cd /d D:\patch\p34185253_121020_MSWIN-x86-64\34185253
  opatch apply
  ``` 
- start up the DB, and run
  ```
  sqlplus /nolog
  SQL> Connect "/as sysdba"
  SQL> shutdown
  SQL> startup upgrade
  SQL> quit
  cd %ORACLE_HOME%\OPatch
  SET ORACLE_SID=[SID]
  datapatch -verbose
  sqlplus /nolog
  SQL> Connect "/as sysdba"
  SQL> shutdown
  SQL> startup
  ``` 

- On DB Tier login as SYS and run these SQL
  ```
  grant execute on DBMS_METADATA_UTIL to apps;
  alter package APPS.AD_ZD_ADOP compile body;
  ```
-  Patch the Weblogic server again. In patch `38073442`, which contains patch `37927515`, unzip the files `PG6B.jar` and `patch-catalog_28017.xml` to `%FMW_HOME%\utils\bsu\cache_dir`. Then rollback the previous patch and apply this one:
    ```
    cd %FMW_HOME%\utils\bsu
    bsu.cmd -remove -patchlist=E7HI -prod_dir=%FMW_HOME%\wlserver_10.3 -verbose    
    bsu.cmd -prod_dir=%FMW_HOME%\wlserver_10.3 -patchlist=PG6B -verbose -install
   ```  
- Copy `msvcr71.dll` to `C:\oracle\TST\fs1\EBSapps\10.1.2\BIN` (if not done yet)

- Apply patch `31864846` (FNDMDGEN IS CRASHING WHILE GENERATING MESSAGE FILE IN WINDOWS 2016) by 
  >  `adop phase=apply patches=31864846 hotpatch=yes`
 
- Now you can apply patch `37182900` (Oracle E-Business Suite Release 12.2.15):
    > `adop phase=apply patches=37182900 apply_mode=downtime`
    - If you get error about `adjava` 
      - Close the error dialog. The adop program will then exit. Close the command prompt.
      - From the log file, you can see which adjava commands has error. 
      - Open a new session (with updated profile), and run these commands manually:
        ```
        adjava -ms128m -mx256m -Xrs -Dxdo.xliff.source=EBS -nojit oracle.apps.ad.jri.UnzipFile ^
        C:\oracle\TST\fs1\FMW_Home\Oracle_EBS-app1\applications\oacore\html ^
        C:\oracle\TST\fs1\FMW_Home\Oracle_EBS-app1\applications\oacore\html\ebsuix-install.zip

        adjava -ms128m -mx256m -Xrs -Dxdo.xliff.source=EBS -nojit oracle.apps.ad.jri.UnzipFile ^
        C:\oracle\TST\fs1\FMW_Home\Oracle_EBS-app1\applications\oacore\html ^
        C:\oracle\TST\fs1\FMW_Home\Oracle_EBS-app1\applications\oacore\html\OracleFont.zip
        ```
      - Continue the patching process again by `adop phase=apply patches=37182900 apply_mode=downtime restart=yes`
  
  - If you encounter error of `adgrants.sql` complaining `Object grant is missing from APPS`
    - Log on the DB as sysdba and run:
    ```
    grant ALL on PLSQL_PROFILER_DATA to APPS;
    grant ALL on PLSQL_PROFILER_DATA to APPS;
    grant ALL on PLSQL_PROFILER_RUNS to APPS;
    grant ALL on PLSQL_PROFILER_RUNNUMBER to APPS;
    grant ALL on PLSQL_PROFILER_UNITS to APPS;
    grant ALL on DBA_DATAPUMP_JOBS to APPS;
    grant ALL on DBA_DATAPUMP_SESSIONS to APPS;  
    grant ALL on DBMS_DATAPUMP to APPS;  
    grant ALL on DBMS_METADATA to APPS;  
    ```
    - On Apps session run `adcrtl` -> Show worker status (see which worker is failed) -> Tell worker to restart a failed job (enter that worker #)

- After it's done, run `adop phase=cleanup`
- Startup all process, and now you can see the new `Redwood` Look and Feel:
![alt](https://github.com/symbolthree/oracle-ebs-install/blob/main/pic/redwood-02.png)
![alt](https://github.com/symbolthree/oracle-ebs-install/blob/main/pic/redwood-01.png)

### 