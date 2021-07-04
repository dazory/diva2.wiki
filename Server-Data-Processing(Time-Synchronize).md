# Data Processing

<br/>

# **경로 수정**


🕒**데이터 가공(시간동기화)**


[TimeSynchronization/makejsonThread.cpp](https://github.com/dazory/diva2/blob/main/Server/TimeSynchronization/makejsonThread.cpp)


```cpp
MakeJson* j = new MakeJson("json 파일들이 저장될 위치");
```
<br/>

[TimeSynchronization/main.cpp](https://github.com/dazory/diva2/blob/main/Server/TimeSynchronization/makejsonThread.cpp)

```cpp
string command = "mkdir -p json 폴더 만들어질 위치"
```
<br/>

# **동작 방식**


🕒**데이터 가공(시간동기화)**

**1.  Mobile platform에서 raw data backup**

mobileplatform에서 server로 취득한 데이터 폴더 전송 후

Server/DIVA2_DATA/YYYYMDD_0

위 경로에 데이터가 저장된 것을 확인한다.

<br/>**2. JSON 폴더 생성**

```cpp
string command = "mkdir -p /home/cvlab2/DIVA2/diva2-server/DIVA2_DATA/"+timestamp+"_0/JSON";
    
    const char *c = command.c_str();
    system(c);
```

Server/DIVA2_DATA/YYYYMDD_0에 Json 폴더가 새로 생성된다.

<br/>**3. MakeJsonThread 동작**

```cpp
// makejsonThread
    MakeJsonThread mMakeJsonThread;
    thread makejsonThread(&MakeJsonThread::run, &mMakeJsonThread);
    makejsonThread.join();
```

MakeJsonThread가 돌면서 데이터들이 시간동기화 되고, 토근값으로 연결된 data들이 json 형식으로 저장된다.

<br/>

**코드가 실행이 안될 경우**

취득된 데이터 폴더 이름이 오늘 날짜와 같은지 확인한다.

→ 오늘 날짜로 timestamp가 찍힌 폴더를 시간동기화 하도록 하였기에 오늘 날짜로 폴더 이름이 되어 있는지 확인해준다.