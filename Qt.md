# Windows

## Windows 10
* VS2015 x32 ( VS2015 is last compiler to support x32 )
* https://developer.microsoft.com/en-us/windows/downloads/windows-10-sdk
 C:\Program Files (x86)\Windows Kits\10\

### Fix Debugging or Resource Compiler (rc.exe)
If install of new Windows SDK breaks integrated debugging in the IDE or resource.compiler.

If you get 
LINK : fatal error LNK1158: cannot run 'rc.exe'

Find rc.exe from desired Win SDK and arch:
```
cd "C:\Program Files (x86)"
dir /s rc.exe
 Directory of C:\Program Files (x86)\Microsoft SDKs\Windows\v7.1A\Bin
 Directory of C:\Program Files (x86)\Windows Kits\10\bin\10.0.17134.0\x86
````
Add environment variable and append to PATH
````
WIN-SDK-10-x86
PATH=%PATH%;%WIN-SDK-10-x86%
````
#### Debugger (cdb.exe)
````
cd "C:\Program Files (x86)"
dir /s cdb.exe
C:\Program Files (x86)\Windows Kits\10\Debuggers\x86\cdb.exe
````
* Qt Creator > Tools > Options > Debuggers
  * C:\Program Files (x86)\Windows Kits\10\Debuggers\x86\cdb.exe
