# Powershell csv file 읽어서 대량 파일 처리 

### file.csv 에 파일명 읽어서 source 경로의 파일을 target 경로로 copy
```shell
import-csv D:\file.csv | foreach-object {dir D:\ -Recurse -Filter $_.file | copy -Destination C:\DataLake\} 

```