# 1. Description

Help for CASTBackupper
The utility offers functions to help backup and restore of CAST schemas, when CSS2 is used. It relies on CSSbackup.exe utility for backup/restore and on psql.exe for schema inspection. It helps for multiple schema backup/recovery operations.

## 1.1 Version

The table below indicates the current version of the Extension and history of versions.

- Version: 1.0.0
- Date: 08/08/2017
- Key Notes: First release

## 1.2 Use Cases

The Extension is covering the following use cases:

Routine operation of backup and restore of CSS2 CAST schemas, especially when a large number of schema have to be managed.

# 2. Compatibility

## 2.1 CAST AIP Compatibility

The following table gives the list of CAST AIP configurations where the Extension has been implemented:

- CAST AIP Release: 7.3.0
- Has previously worked: 8.2.4
- In Version of Extension: 1.0.0
- .NET Framework 4.0

## 2.2 Other Technology Compatibility

The Extension has been implemented in the following context:

Only CSS2 database.

## 2.3 Recent Implementation

Extension is currently used in customer's environment (LEONARDO, SOGEI) to help backup/restore.

# 3. Prerequisites & Installation

## 3.1 Prerequisites

The following table gives the complete list of technical prerequisites to be met before installing the Extension:

- CAST 7.3.0 or above
- CSS2 Database
- .NET 4.0

## 3.2 Installation Instructions

Extension can be downloaded from CAST Extend as extension package. Simply copy the content of package folder in any user-defined preferred installation path (i.e. C:\Program Files\CASTUtils\CastBackupper), and then launch CastBackupper.exe. OS might require to trust the application: the way to do it usually relies on the type of user, the OS Version and the domain security policies. Usually, locating applications in C:\Program Files subfolders might address all security issues.

# 4.1 How to Use

Main screen is divided into two tabs:
-	Main tab
 
It contains main controls for operation. The field “Schema triplet names/regex list” contains a comma-separated list of schema information for backup/restore, which defines the set of schemas to be considered. Regular expressions (regex) can be used to define each list member, for multiple selections. The only limitation is the use of comma characters, which is used as list separator and not included in the regex. Nevertheless, a wildcard character “%” can be used to simplify regex. For instance:
-	my%schema_local 			is interpreted as my(any sequence of chars)schema_local
-	sc[a-z]+_central,sc[a-z]+_local 	is interpreted as two distinct patterns (sc[a-z]+_central and sc[a-z]+_local)
The way this list is interpreted depends also on the configuration of the switches:
 
-	If “FULL” is selected, then any other option is ignored (field content included) and operations are accomplished for ALL schemas.
-	If “Specific schema” is selected, then each list member is interpreted as a single complete schema name (or pattern)
-	If “Central” and/or “Local” and/or “Mngt” are selected, then for each result for each item list, then the corresponding suffix “_central”, “_local” and “_mngt” is applied. For instance:
If text box contains app1,app2 and “Central” and “Local” are selected, then operation are made for these schemas:
app1_central, app1_local, app2_central, app2_local
Another use case is through “Select schemas…” button. It shows a selectable list of all available schemas: selecting some of them and accepting (button “OK”), then the text box is automatically filled with the selection.
 
The text box “Argument template” shows the CSS command argument template that will be used for operation, and the argument template used for schema drop batch.
-	Settings tab
 
It contains all settings to adapt the tool to the operational environment:
-	“Backup Command”: The full path for CSSBackup.exe file.
-	“Restore Command”: The full path for CSSRestore.exe file.
-	“PostgreSQL Command full path”: The full path for psql.exe utility.
-	“Password”: the CSS2 password for user “operator”.
-	“Operations folder”: the folder used to store backups, or to pick backups from for restore.
-	“Host name”: the CSS2 host name (or IP).
-	“Host port”: the CSS2 port.
It is possible to obtain quick help info simply hovering on controls.
Before backup operation, it checks whether other backup exist in the operations folder: if yes, it asks if those backups have to be removed, or renamed (a timestamp yyyyMMddHHmmss suffix is appended to name) or if the operation must be cancelled.
 
Before restore operations, it checks whether the schema already exists in CSS2. If so, it is dropped before the restore (with no confirmation). Furthermore, it checks whether all necessary backups exist in the operations folder. If not, operation is cancelled.
During operations, a status form is displayed as follows:
 
It shows the list of operations to accomplish, with their state. For each step, it shows the executed command and all passed parameters. The block in the lower part shows the operations log. When operations are completed, then a button to close the form is added (“Operation ended, click to close”):

## 4.2 Documentation History

Application is self-documented through Help menu item.

# 5. What Results Can be Expected

## 5.1 Outputs

Application produces CSS2Backup-formatted backup files, plus logs.

## 5.2 Objects

No extra objects are generated.

## 5.3 Links

No extra links are generated.

## 5.4 Quality Rules

No extra quality rules are generated.

# 6. Known Limitations

## 6.1 Limitations

Operations only on CSS2 DB server.

## 6.2 Possible Evolution

- No roadmap at the moment.

# 7. Components Present in the Package

(extension folder)\Application\CastBackupper.exe
(extension folder)\Application\CastBackupper.exe.config
(extension folder)\Application\dropschema.bat
(extension folder)\Application\helpFile.htm
(extension folder)\Application\listschema.bat
(extension folder)\Application\helpFile_file  (Pictures for Help pages, styles, etc.)

# 8. Version of Documentation Used

Version 2.1 of "Extension - Template description page" is used for this document.

