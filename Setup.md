## Setup

### Zabbix server installation (Linux)
1. Install and configure Zabbix server (4.0+) as per documentation
2. Import templates from zbx_templates folder

### Zabbix agent installation (It was tested on Windows, however will work for Linux as well with some modifications)
1. Install zabbix agent on management server (hub). 
- Zabbix agent service can be configured to be run under domain account, it will allow to use Integrated Security for database connection (mainly applicable for MSSQL and DB2, but in some cases can be used for Oracle as external user)
- If domain account is in use - change permissions for installation folder
2. Install required database client software on management server
- Client for MSSQL is already part of .Net
- Path for Oracle ODP.NET is hardcoded in zbxoracle.ps1 and should be reviewed if required (will be changed in future if there is a requirement to do so)
- Windows PostgreSQL client only installation can be done by deselecting PosgreSQL Server installation during PostgreSQL process and installing only libraries and tools
3. Copy zbxpwsh to management server and change permissions on it to allow zabbix agent's account to read and write (log file only)
- update zabbix agent's configuration by adding Include directive pointed to zabbix_agentd.conf.d folder in zbxpwsh (Restart agent after)
4. Add line of random symbols in etc/.pwkey file, it will be used for encryption/decryption. Password for database connection is stored in Zabbix configuration in encrypted form and decrypted when script is executed (see Library-StringCrypto.psm1 module for details, it has to be used to create encrypted password)

### Zabbix configuration
1. Create required hosts, agent interface will be pointing to management host's agent
- For consistency {HOST.HOST} and {HOST.NAME} ideally should be in some defined and well know format, for example:

{HOST.HOST}

[ORADB|MSSQL|DB2LUW|PGSQL] hostname.domain [{$SERVICE}|{$PORT}]

{HOST.NAME} 

[ORADB|MSSQL|DB2LUW|PGSQL] hostname.domain[/|:][{$SERVICE}|{$PORT}]
 
2. Update appropriate macroses, mainly {$HOSTNAME} and {$SERVICE}
- {$SERVICE} represents specific information for particular database technology 
 * Instance name for Oracle
 * Instance name for MSSQL
 * Database name for DB2 LUV
- For PostgreSQL {$SERVICE} is not required as {$PORT} is used instead 
 