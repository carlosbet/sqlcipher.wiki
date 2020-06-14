# How to compile SQLCipher 4.4.0 on Win64
---

## Requeriments

* Used working environment: Windows 7 Proffesional(SP1) x64 and Visual Studio Community 2019 16.5.0
* [ActiveState ActiveTcl 8.6 Community Edition](https://www.activestate.com/activetcl/downloads)
* [OpenSSL 1.1.1g](https://wiki.openssl.org/index.php/Binaries)

### 1. Getting a Git Repository

```git
git clone https://github.com/carlosbet/sqlcipher.git
```

![Git Clone](IMG/How_To_Compile/GitClone.png)

At this moment (2020/06/13) this process works fine with the _master_ branch of the repository. But always we can change to the _v4.0.0 tag_ if we need to use the specific versión.

```git
git tag | tail
git checkout tags v4.0.0
```

![Git show last tags](IMG/How_To_Compile/GitTagTail.png)

![Git checkout to 4.0.0 tag](IMG/How_To_Compile/GitCheckoutTag440.png)

### 2. Install ActiveTcl 8.6

Such as indicate in SQLCipher documentation:

> SQLite does not require Tcl to run, but a Tcl installation is required by the makefiles (including those for MSVC). SQLite contains a lot of generated code and Tcl is used to do much of that code generation.

ActiveState offers a Tcl distribution (ActiveTcl) for Windows, Linux and Mac, pre-bundled with top Tcl/Tk modules. This distribution is free for development use. Just we download and install with default options  (Install for all users, and accept the default path of C:\Tcl).

### 3. Install OpenSSL

OpenSSL does not provide pre-compiled binaries directly, but some people have offered to provide OpenSSL binary distributions for selected operating systems. In the [wiki of OpenSSL], we can obtain a list of these distributions. 

For me, the first [Shining Light Productions](https://slproweb.com/products/Win32OpenSSL.html) is the best option. We download [Win64 OpenSSL v1.1.1g](https://slproweb.com/download/Win64OpenSSL-1_1_1g.exe).

During installation, we change the destination folder to _C:\\dev\\OpenSSL-Win64_:

![OpenSSL installation path](IMG/How_To_Compile/OpenSSL_ChangeDir.png)

And change the location of the _.DLLs_ to be inside the OpenSSL binaries (_/bin_) directory:

![OpenSSL binaries directory](IMG/How_To_Compile/OpenSSL_BinariesDirectory.png)

Finally, we install:

![OpenSSL binaries directory](IMG/How_To_Compile/OpenSSL_Ready2Install.png)

### 4. Edit Makefile.msc

Now we edit the file _Makefile.msc_ to adapt this to our environment. I prefer work with a copy of original file...

We need to disable incremental linking to compile without errors. By default _nmake_ use incremental linking, add _/INCREMENTAL:NO_ to _LDLFLAGS_ variable:

```
LDFLAGS = $(LDFLAGS) /INCREMENTAL:NO
```

![LDLFLAGS Disable nmake incremental linking](IMG/How_To_Compile/DisableIncrementalLinking.png)

Such as indicate in SQLCipher documentation:

> Building SQLCipher is similar to compiling a regular version of SQLite from source a couple small exceptions:
>
> 1. You must define SQLITE_HAS_CODEC and either SQLITE_TEMP_STORE=2 or SQLITE_TEMP_STORE=3`
> 2. You will need to link against a support cryptograpic provider (OpenSSL, LibTomCrypt, CommonCrypto/Security.framework, or NSS)

We change _\-DSQLITE\_TEMP\_STORE_ from 1 to 2, add _\-DSQLITE\_TEMP\_STORE_ to the _TCC_ and _RCC_ variables and finally add _\-IC:\\dev\\OpenSSL\-Win64\\include_ to _TCC_ and _RCC_ variables:

```
TCC = $(TCC) -DSQLITE_TEMP_STORE=2
RCC = $(RCC) -DSQLITE_TEMP_STORE=2

TCC = $(TCC) -DSQLITE_HAS_CODEC
RCC = $(RCC) -DSQLITE_HAS_CODEC

TCC = $(TCC) -IC:\dev\OpenSSL-Win64\include
RCC = $(RCC) -IC:\dev\OpenSSL-Win64\include
```

![TCC and RCC flags](IMG/How_To_Compile/TCC_RCC_Flags.png)

Add _/LIBPATH:C:\dev\OpenSSL-Win64\lib /LIBPATH:C:\dev\OpenSSL-Win64\lib\VC_ to the _LTLIBPATHS_ variable, then add _capi.lib_, _padlock.lib_, _libcrypto.lib_, _libssl.lib_ to the _LTLIBS_ variable. Note that these filenames are just the list of files from C:\dev\OpenSSL-Win64\lib. If you have different files in your directory, use your filenames instead.

```
LTLIBPATHS = $(LTLIBPATHS) /LIBPATH:C:\dev\OpenSSL-Win64\lib /LIBPATH:C:\dev\OpenSSL-Win64\lib\VC
LTLIBS = $(LTLIBS) capi.lib padlock.lib libcrypto.lib libssl.lib
```

![LTLIBPATHS and LTLIBS OpenSSL libs](IMG/How_To_Compile/OpenSSL_Libs.png)

### 5. Change Names (Optional)

By default, the name of the binaries is SQLite. We will change this name to SQLCipher. For this, we change the following lines:

* SQLITE3DLL - Should be changed to sqlcipher

![Change DLL Name](IMG/How_To_Compile/Change_DLL_Name.png)

* SQLITE3LIB - Should be changed to sqlcipher

![Change Import Library Name](IMG/How_To_Compile/Change_Lib_Name.png)

* SQLITE3EXE - Should be changed to sqlcipher

![Change Shell Executable Name](IMG/How_To_Compile/Change_EXE_Name.png)

* SQLITE3EXEPDB - Should be changed to sqlcipher

![Change PDB Name](IMG/How_To_Compile/Change_PDB_Name.png)

* Finally we do a case sensitive & whole word search-n-replace, changing sqlite3.def to sqlcipher3.def (you should find 5 instances):

![Change .def file names](IMG/How_To_Compile/Change_DEFs.png)

### 6. Compile SQLCipher

Open _**x64** Native Tools Command Prompt for VS 2019_, create a directory to compile and execute _nmake_ to compile SQLCipher:

```shell
nmake /f ..\sqlcipher\MyMakefile.msc TOP=..\sqlcipher
```

![nmake compile SQLCipher](IMG/How_To_Compile/nmake_SQLCipher.png)

And... _Yabba Dabba Doo_ SQLCipher successfully compiled :stuck_out_tongue_closed_eyes: :stuck_out_tongue_closed_eyes: :stuck_out_tongue_closed_eyes:

![SQLCipher compile results](IMG/How_To_Compile/SQLCipherCompiled.png)

Copy _libcrypto-1_1-x64.dll_ and _libssl-1_1-x64.dll_ to results directory to ensure all work:

```shell
copy c:\dev\OpenSSL-Win64\*.dll .\
```

![Copy OpenSSL DLLs](IMG/How_To_Compile/Copy_OpenSSL_DLLs.png)

Enjoy!! :sunglasses: 

![Running SQLCipher](IMG/How_To_Compile/SQLCipherRunning.png)

![Runnig SQLCipher](IMG/How_To_Compile/Export.png)
---
PD:_Thanks a lot to the SQLite community and a Zetetic and its community for offering these products as open-source code._ :clap: :clap: :clap: