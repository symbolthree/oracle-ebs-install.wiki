>[!NOTE]
Unlike what's Oracle sugguest to do, the 19c database we're going to setup is **single-tenant**. Since this EBS instance is for development purpose, it's no need to make it to PDB; keep it as CDB is simple yet adaquate for our use.

- Edit the init file of Oracle 12.1 database `C:\oracle\[SID]\12.1.0\database\init[SID].ora`
  - Comment out parameter `OLAP_PAGE_POOL_SIZE`
    - `#olap_page_pool_size = 4194304`

- Start the database and make sure this parameter value is zero. It is required for 19c upgrade to be successful.
    ```
    SQL> show parameter olap
    NAME                                 TYPE        VALUE
    ------------------------------------ ----------- --------
    olap_page_pool_size                  big integer 0
    ````

- Download installation file `WINDOWS.X64_193000_db_home.zip` from 
  > https://www.oracle.com/ca-en/database/technologies/oracle19c-windows-downloads.html

- Create a new folder `C:\oracle\[SID]\db19c\home` and unzip the file to there

- Run `C:\oracle\[SID]\db19c\home\setup.exe` to setup the Oracle home:
  - Select "Set Up Software only"
  - Select "Single instance database installation"
  - Select "Enterprise Edition"
  - Select "Use Windows build-in account"
  - Set Oracle Base to `C:\oracle\[SID]\db19c`

- Copy the whole `appsutil` folder from `C:\oracle\[SID]\12.1.0` to `C:\oracle\[SID]\db19c\home`
  - `xcopy C:\oracle\[SID]\12.1.0\appsutil C:\oracle\[SID]\db19c\home\appsutil /E /H /Y /I`

- Copy JRE 1.8 from Oracle home to appsutil and set the NLS data
    ```
    SET ORACLE_HOME=C:\oracle\[SID]\db19c\home
    SET Path=%ORACLE_HOME%\bin;%ORACLE_HOME%\perl\bin;%PATH%
    SET PERL5LIB=%ORACLE_HOME%\lib\per\site\lib
        
    xcopy %ORACLE_HOME%\jdk\jre %ORACLE_HOME%\appsutil\jre /E /H /Y /I
    copy %ORACLE_HOME%\jlib\orai18n.jar %ORACLE_HOME%\appsutil\jre\lib\ext

    cd %ORACLE_HOME%\nls\data\old
    perl cr9idata.pl
    ``` 

- Change registry value of key `ImagePath` under
    > `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\OracleService[SID]`
    - Remove the double quotes in the value `"c:\oracle\r122\12.1.0\bin\ORACLE.EXE" R122`. 
This change will fix the bug that DBUA cannot determine the 12.2 DB version

- Start the Database Upgrade Assistant `c:\oracle\[SID\db19c\home\bin\dbua.bat -keepEvents`
  - Select the original 12.1 database for upgrade
  - Enter SYSDBA username `SYS` and the password
  - Ignore warning and next
  - Select all upgrade options
  - Select `I have my own backup and restore strategy`
  - do not create any Listener
  - Uncheck Enterprise Manager

- The whole process could take an hour; the most time-consuming step is the recompiling of invalid objects.

- Copy profile file from the 12.1 oracle home to 19c:
  - `copy C:\oracle\[SID]12.2\[SID]_[host].cmd c:\oracle\[SID\db19c\home\[SID]_[host].cmd`
  - Global replace the 12.1 Oracle home path `C:\oracle\[SID]\12.1.0` with 19c home path `C:\oracle\[SID]\db19c\home`
  - Comment out the variable `LOCAL`

- Edit the context file in 19c `c:\oracle\[SID\db19c\home\appsutil\[SID]_[host].xml`
  - Global replace the 12.1 Oracle home path `C:\oracle\[SID]\12.1.0` with 19c home path `C:\oracle\[SID]\db19c\home`
  - Change the `s_database` value from `db121` to `db19` 
    - `<config_option type="database" oa_var="s_database">db19</config_option>`
  - Change the `s_db_homename` value to the Oracle home key for 19c:
    - You can find the key name in `C:\Program Files\Oracle\Inventory\ContentsXML\inventory.xml`
    - `<HOMENAME oa_var="s_db_homename" osd="NT">OraDB19Home1</HOMENAME>`  
  - Change the listener name `s_dlsnname` to use the new Oracle key
    - `<oa_process_name oa_var="s_dlsnname" osd="NT">Oracle[Oracle Key]TNSListener[SID]</oa_process_name>`

- Edit the new `init[SID].ora` file just created in 19c upgrade
  - Change `diagnostic_dest` to 19c path
  - Add parameters 
    ```
    sec_case_sensitive_logon=FALSE
    event="10946 trace name context forever, level 8454144"
    ```  
- Check Windows system variables and remove any entries related to DB 12.1

- Using the new profile file, log on to the database, and check the parameters we just set are effective:
    ```
    C:\>sqlplus
    SQL*Plus: Release 19.0.0.0.0 - Production on Fri Nov 28 16:57:38 2025
    Version 19.3.0.0.0
    Copyright (c) 1982, 2019, Oracle.  All rights reserved.
    Enter user-name: / as sysdba
    Connected to:
    Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production Version 19.3.0.0.0
    SQL> show parameter sec_case
    NAME                                 TYPE        VALUE
    ------------------------------------ ----------- ------------------------------
    sec_case_sensitive_logon             boolean     FALSE
    SQL> show parameter event
    NAME                                 TYPE        VALUE
    ------------------------------------ ----------- ------------------------------
    event                                string      10946 trace name context forev
                                                    er, level 8454144
    ```

- Run `adconfig` to re-generate all the configuration files
  ```
   cd %ORACLE_HOME%\appsutil\bin
   adconfig -contextfile=%CONTEXT_FILE%
  ``` 

- Listener files are created in `%ORACLE_HOME%\network\admin\[SID_host]`. Add this line to file `sqlnet.ora` to allow passwords be case insensitive:
  - `SQLNET.ALLOWED_LOGON_VERSION_SERVER=10`

- Run `%ORACLE_HOME%\appsutil\scripts\[SID]_[host]\adautocfg.cmd` again. This time it should have all error fixed.
 
- Create the CDB MGDSYS schema
  ```  
  cd %ORACLE_HOME%\rdbms\admin
  sqlplus / as sysdba @catmgd.sql
  ```

- Fix Directory objects which are still referenced to 12.1 Oracle home:
   ```
  CREATE OR REPLACE directory APPS_DATA_FILE_DIR as '%ORACLE_HOME%\appsutil\outbound\TST_demo'
  CREATE OR REPLACE directory DATA_PUMP_DIR as '%ORACLE_HOME%/rdbms/log/'
   ```

- Fix invalid status on package `AD_ZD_PREP`:
  ```
    grant execute on SYS.XDB_MIGRATESCHEMA to APPS;
    grant select, insert, update, delete on sys.xdb$moveSchemaTab to apps;
    grant select, insert, update, delete on sys.xdb$moveSchemaTab to EBS_SYSTEM;
    grant select on dba_xml_schemas to apps;
    alter package APPS.AD_ZD_PREP compile; 
  ```
- Start the apps services and now the EBS is running on 19c database now.