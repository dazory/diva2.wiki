# Welcome to the diva2 wiki!

## DIVA2를 다운받자마자 해야하는 것들

1. `diva2/protobuf` 폴더로 이동한 뒤, header file 만드는 명령어 실행하기

   ``` bash
   cd /diva2/protobuf
   protoc --cpp_out=./ sensors.proto
   protoc --proto_path=./ --python_out=./ sensors.proto
   ```


## Ground Station 실행하기
