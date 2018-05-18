Will write in more detail here some other time. For now, have some configure commands for building openssl & Qt5 statically

#### 64-bit:
```batch
perl Configure VC-WIN64A no-shared threads

configure -prefix C:\Qt\5.10.1\Static_x64 -platform win32-msvc -release -opensource -confirm-license -static -ltcg -nomake examples -nomake tools -nomake examples -nomake tools -openssl-linked OPENSSL_LIBS="-llibssl -llibcrypto" -I C:\Progra~1\openssl\include  -L C:\Progra~1\openssl\lib
```


#### 32-bit:
```batch
perl Configure VC-WIN32 no-shared threads

configure -prefix C:\Qt\5.10.1\Static_x86 -platform win32-msvc -release -opensource -confirm-license -static -ltcg -nomake examples -nomake tools -nomake examples -nomake tools -openssl-linked OPENSSL_LIBS="-llibssl -llibcrypto" -I C:\Progra~2\openssl\include  -L C:\Progra~2\openssl\lib
```