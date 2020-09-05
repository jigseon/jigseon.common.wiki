## Solution 생성

1. Empty Solution 생성

2. precomplied Header 추가
  * Header Files
    * stdafx.h
  * Source Files
    * stdafx.cpp
      
      ```c++
      #include "stdafx.h" // 추가
      ```

3 property Settings (`Configuration`: ALL, `Platform`: ALL)
  * Configuration Properties -> General  
     * Character Set : `Use Unicode Character Set`
     * Output Directory
        * Release(Win32) : `$(SolutionDir)out\x86_release\`
        * Release(x64)   : `$(SolutionDir)out\x64_release\`
        * debug(Win32)   : `$(SolutionDir)out\x86_debug\`
        * debug(x64)     : `$(SolutionDir)out\x64_debug\`

  * C/C++ -> General
     * Warning Level : `Level4(/W4)`
     
  * C/C++ -> Precompiled Headers
     * Precompiled Header : `Use(/Yu)`
     * stdafx.cpp 선택 : C/C++ -> Precompiled Headers
        * Precompiled Header : `Create(/Yc)`

  * C/C++ -> Command Line
     * `/I ".." /I $(SolutionDir)`
 
  * Build Events -> Post-Build Event
    ```
    echo "[*] Copy binary to debuggee..."
    copy $(TargetPath) x:\
    echo "[*] Copy binary to debuggee...Done"    
    ```

## Lib 파일 사용
  * Add -> NewFilter -> ABC
     * 필요한 `ABC header 파일 추가`

  * Linker -> Command Line
     * `/LIBPATH:$(TargetDir) ABC.lib`
  
  * Build dependencies
     * Lib을 사용해야하는 Solution -> Build Dependencies-> Project Dependencies -> Lib 프로젝트 추가