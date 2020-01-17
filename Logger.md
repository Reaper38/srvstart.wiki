# Programmatic Support for Windows NTServices
Note that wherever this document refers to Windows NT, the comments apply to both Windows NT 4,
Windows 2000, and laterversions, unless stated otherwise. You can find the latest version of this 
document on­line at

LOGGER is a general­purpose library for logging text messages to one or more destinations, including 
stdout, operating systems filesor the Windows NT Event Log. It also includes a set of macro definitions 
which are useful for embedding debug statements into compiledcode. These debug statements can be 
preprocessed out of the release version of code.
## 1 Copyright and Distribution
This article is Copyright (C) 2000 Nick Rozanski.

LOGGER is distributed under the terms of the GNU General Public Licenseas published by the Free Software 
Foundation (675 MassAve, Cambridge, MA 02139, USA) They are distributed in the hope that they will be 
useful, but WITHOUT ANY WARRANTY; withouteven the implied warranty of MERCHANTABILITY or FITNESS FOR A 
PARTICULAR PURPOSE. See the GNU General Public Licensefor more details.
## 2 Effectivity
This article applies to the following versions of software:

Table 1: 

|Effectivity|Software Version|Platform|
|-----------|:--------------:|--------|
|LOGGER|2.1|Windows NT 4 (Service Pack 4+)|

You can check the version of LOGGER by running the following shell command against it (new in version 2.1):

find "\*\*\*" logger.dll

You will see output similar to the following:

\*\*\* LOGGER version 2.10 Copyright (C) 1998 - 2000 Nick Rozanski (##############)

LOGGER should work on Windows 95 / 98 (apart from the Event Log functionality) but I have not tested it on these platforms. Support for the Sybase functionality is being phased out (I no longer work for Sybase).

## 3 Pre­Requisites
### 3.1 Windows NT
### 3.2 Linux
## 4 Background
## 5 Synopsis
### 5.1 LoggerConfigure
### 5.2 LoggerSetFilter
#### 5.2.1 LoggerSetFilter Example
### 5.3 LoggerGetUnusedLogger
### 5.4 LoggerWriteMessage
#### 5.4.1 LoggerWriteMessage Example
### 5.5 LoggerMarkUnused
### 5.6 LoggerSetDebugLevel
### 5.7 LoggerGetDebugLevel
## 6 Macros
### 6.1 Macro Examples
## 7 Bugs
## 8 Version History