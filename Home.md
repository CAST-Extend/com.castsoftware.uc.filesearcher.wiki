# 1. Description

Recursively scans files in a folder to search for extensions or regular expression patterns.
Give results as treeview or text for copy/paste reporting.

## 1.1 Version

The table below indicates the current version of the Extension and history of versions.

- Version: 1.1.0
- Date: 21/11/2017
- Key Notes: Added editing capabilities

## 1.2 Use Cases

The Extension is covering the following use cases:

Source file exploring, to help detecting file types before packaging; pattern search, to test search patterns without running operations on CMS.

# 2. Compatibility

## 2.1 CAST AIP Compatibility

The following table gives the list of CAST AIP configurations where the Extension has been implemented:

- CAST AIP Release: Any
- Has previously worked: Any
- In Version of Extension: 1.0.0
- .NET Framework 4.0

## 2.2 Other Technology Compatibility

Utility has no constraints over CAST environment.

## 2.3 Recent Implementation

Extension is currently used in customer's environment to help analysis and assessments.

# 3. Prerequisites & Installation

## 3.1 Prerequisites

The following table gives the complete list of technical prerequisites to be met before installing the Extension:

- .NET 4.0

## 3.2 Installation Instructions

Extension can be downloaded from CAST Extend as extension package. Simply copy the content of package folder in any user-defined preferred installation path (i.e. C:\Program Files\CASTUtils\FileSearcher), and then launch FileSearcher.exe. OS might require to trust the application: the way to do it usually relies on the type of user, the OS Version and the domain security policies. Usually, locating applications in C:\Program Files subfolders might address all security issues.

# 4.1 How to Use

Two search functions are available:

1) Recursively search all files in a folder, then group them by extension
- Fill the “Select search folder” box with folder start point path (or click on “Select folder…” to select it through folder navigation)
- Click on “Start file type search”

Search results will be displayed in two fashions:

- Tree view: files grouped by extension, then by folder, with counting information.
- Text view, with the same grouping, useful for copy/paste

2) Recursively search all files in a folder, using a name pattern (standard Windows with wildcards) and a regular expression to find occurrences in files
- Fill the “Select search folder” box with folder path (or click on “Select folder…” to select it through folder navigation)
- Fill the “File name pattern” box with the name pattern (ex. “*.java”)
- Fill the “Regex to find” box with the regular expression to use for scanning (ex. “\s[a-zA-Z]+\(“)
- Click on “Start pattern search” to start the search

Search results will be displayed in two fashions:

- Tree view: patterns found, grouped by file, with counting information. For each pattern, the position is given as “(L [line number], P [position in line])”
- Text view, with the same grouping, useful for copy/paste

**Editing files**

Right-clicking on a node of the tree view, if it contains a full-path file name, a menu strip is opened with the options “Use internal editor” and “Use associated app” (“Cancel” to close the floating menu).
 
Selecting “Use internal editor”, the file will be edited with the internal editor. Selecting “Use associated app”, the default Windows application associated with the file will be opened.

**NOTE**: this choice will be stored as a future default, and this default will be used when double-clicking on the node.

**Setting up the internal editor**

The internal editor is defined in the Settings (Menu File\Settings…):
 
In the “Default editor path” settings, put the full path of the editor, then click on “Save”


## 4.2 Documentation History

Application is self-documented through Help menu item.

# 5. What Results Can be Expected

## 5.1 Outputs

Search lists in treeview browsable form, or text for copy/paste operations.

## 5.2 Objects

No extra objects are generated.

## 5.3 Links

No extra links are generated.

## 5.4 Quality Rules

No extra quality rules are generated.

# 6. Known Limitations

## 6.1 Limitations

.NET application require an appropriate .NET Framework installed on the computer.

## 6.2 Possible Evolution

- No roadmap at the moment.

# 7. Components Present in the Package

(extension folder)\FileSearcher.exe
(extension folder)\FileSearcher.exe.config
(extension folder)\helpFile.htm 
(extension folder)\helpFile_file  (Pictures for Help pages, styles, etc.)

# 8. Version of Documentation Used

Version 2.1 of "Extension - Template description page" is used for this document.

# Disclaimer
The extension is delivered as-is.
extension is published under GNU LGPL v3 open source license.