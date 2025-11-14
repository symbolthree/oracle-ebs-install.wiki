# Part 6 - Windows 2016 Server

- Upgrade Windows Serve 2012 server to Windows 2016 server is again very straight forward. Just mount the ISO image and run the setup from Windows GUI.
  - Select `Windows Server 2016 Standard (Desktop Experience)`
  - Select `Keep personal files and apps`
  ![server-2016-install-01](https://github.com/symbolthree/oracle-ebs-install/blob/main/pic/server-2016-install-01.png)
  ![server-2016-install-02](https://github.com/symbolthree/oracle-ebs-install/blob/main/pic/server-2016-install-02.png)

- Run `ADAMIN` -> relink all executables

- apply DB Patch `34185253` - Oracle JavaVM Component 12.1.0.2.220719 on Windows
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
-  In patch `38073442`, which contains patch `37927515`, unzip the files `PG6B.jar` and `patch-catalog_28017.xml` to `%FMW_HOME%\utils\bsu\cache_dir`. Then rollback the previous patch and apply this one:
    ```
    cd %FMW_HOME%\utils\bsu
    bsu.cmd -remove -patchlist=E7HI -prod_dir=%FMW_HOME%\wlserver_10.3 -verbose    
    bsu.cmd -prod_dir=%FMW_HOME%\wlserver_10.3 -patchlist=PG6B -verbose -install
   ```  
- copy `msvcr71.dll` to `C:\oracle\TST\fs1\EBSapps\10.1.2\BIN`   

- Apply patch `31864846` (FNDMDGEN IS CRASHING WHILE GENERATING MESSAGE FILE IN WINDOWS 2016) by 
  >  `adop phase=apply patches=31864846 hotpatch=yes`
 
- Now you can apply patch `37182900` (Oracle E-Business Suite Release 12.2.15):
    > `adop phase=apply patches=37182900 apply_mode=downtime`
    - If you get error about `adjava` 
      - Close the error dialog. The adop program will then exit. Close the command prompt.
      - Open a new session (with updated profile), and run this command manually:
        ```
        adjava -ms128m -mx256m -Xrs -Dxdo.xliff.source=EBS -nojit oracle.apps.ad.jri.UnzipFile ^
        C:\oracle\R12\fs1\FMW_Home\Oracle_EBS-app1\applications\oacore\html ^
        C:\oracle\R12\fs1\FMW_Home\Oracle_EBS-app1\applications\oacore\html\ebsuix-install.zip

        adjava -ms128m -mx256m -Xrs -Dxdo.xliff.source=EBS -nojit oracle.apps.ad.jri.UnzipFile ^
        C:\oracle\TST\fs1\FMW_Home\Oracle_EBS-app1\applications\oacore\html ^
        C:\oracle\TST\fs1\FMW_Home\Oracle_EBS-app1\applications\oacore\html\OracleFont.zip
        ```
      - Continue the patching process again by `adop phase=apply patches=37182900 apply_mode=downtime restart=yes`

- After it's done, run `adop phase=cleanup`
### 