## debugging

1. 언어팩은 영어로 사용할 것.

2. Error List를 보지말고 Output을 볼것

3. remote debugging settings
   * Configuration Properties(Debug, x64) -> Debugging -> Remote Windows Debugger
       * Remote Command: `c:\dbg\jigseon.exe`
       * Remote Command Arguments: `Param1 Param2`
       * Working Directory : `c:\dbg`
       * Remote Server Name : `192.168.0.100`