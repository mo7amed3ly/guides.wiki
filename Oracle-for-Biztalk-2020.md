1. Download ODAC 18c 32-bit from the link below:

[https://www.oracle.com/database/technologies/dotnet-odacdev-downloads.html](https://www.oracle.com/database/technologies/dotnet-odacdev-downloads.html)

2. Extract and install ODAC

3. Add Oracle.DataAccess.dll to GAC:

`C:\app\client\Administrator\product\18.0.0\client_3\odp.net\bin\4\OraProvCfg.exe /action:gac /providerpath:C:\app\client\Administrator\product\18.0.0\client_3\odp.net\bin\4\Oracle.DataAccess.dll`

4. Add Oracle.DataAccess.dll to machine configuration:

`C:\app\client\Administrator\product\18.0.0\client_3\odp.net\bin\4\OraProvCfg.exe /action:config /force /product:odp /frameworkversion:v4.0.30319 /productversion:4.122.18.3`