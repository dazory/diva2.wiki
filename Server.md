# Server 

# Server 주요 기능


- (Data Processing)Mobile Platform으로부터 수신한 데이터를 시간동기화 및 데이터 가공
- (Data Storing)가공된 데이터를 DB에 저장

# Data Processing

## **경로 수정**<br/>


🕒**데이터 가공(시간동기화)**


**TimeSynchronization/makejsonThread.cpp**


```cpp
MakeJson* j = new MakeJson(" **json 파일들이 저장될 위치**");
```<br/>


**TimeSynchronization/main.cpp**

```cpp
string command = "mkdir -p json **파일 만들어질 위치**"
```


<br/>💾**데이터 저장**


**DBStoring/~StoringThread.cpp**

```cpp
connection C("dbname = **데이터베이스명** user = **데이터베이스 사용자** 
password =  **비밀번호** \hostaddr = **host 주소** port = **포트번호**");
```

```cpp
string path = "**json이 있는 파일 위치** "
```

# **동작 방식**


🕒**데이터 가공(시간동기화)**

**1.  Mobile platform에서 raw data backup**

mobileplatform에서 server로 취득한 데이터 폴더 전송

 Server/DIVA2_DATA/YYYYMDD_0

위 경로에 데이터가 저장된 것을 확인한다.

<br/>**2. JSON 폴더 생성**

```cpp
string command = "mkdir -p /home/cvlab2/DIVA2/diva2-server/DIVA2_DATA/"+timestamp+"_0/JSON";
    
    const char *c = command.c_str();
    system(c);
```

Server/DIVA2_DATA/YYYYMDD_0에 Json 폴더가 새로 생성된다.

**3. MakeJsonThread 동작**

```cpp
// makejsonThread
    MakeJsonThread mMakeJsonThread;
    thread makejsonThread(&MakeJsonThread::run, &mMakeJsonThread);
    makejsonThread.join();
```

MakeJsonThread가 돌면서 데이터들이 시간동기화 되고, 토근값으로 연결된 data들이 json 형식으로 저장된다.

💾**데이터 저장**

main문에서 각각의 thread가 돌면서 PostgreSQL DB에 저장된다.

```cpp
int main(int argc, char *argv[]){

    // LOG
    LogStoringThread mLogStoringThread;
    thread logThread(&LogStoringThread::run, &mLogStoringThread);
    logThread.join();

    // FRAME
    FrameStoringThread mFrameRawStoringThread;
    thread frameThread(&FrameStoringThread::run, &mFrameRawStoringThread);
    frameThread.join();

    // SCENE
    SceneStoringThread mSceneStoringThread;
    thread SceneThread(&SceneStoringThread::run, &mSceneStoringThread);
    SceneThread.join();

    // Lidar
    LidarStoringThread mLidarStoringThread;
    thread lidarThread(&LidarStoringThread::run, &mLidarStoringThread);
    lidarThread.join();

    // CAM
    CamStoringThread mCamStoringThread;
    thread camThread(&CamStoringThread::run, &mCamStoringThread);
    camThread.join();

    // GPS
    GpsStoringThread mGpsStoringThread;
    thread gpsThread(&GpsStoringThread::run, &mGpsStoringThread);
    gpsThread.join();

    // IMU
    ImuStoringThread mImuStoringThread;
    thread imuThread(&ImuStoringThread::run, &mImuStoringThread);
    imuThread.join();

    // CAN
    CanStoringThread mCanStoringThread;
    thread canThread(&CanStoringThread::run, &mCanStoringThread);
    canThread.join();
        
}
```

**thread 코드 구성**

예시 : CamStoringThread.cpp

나머지 Thread도 같은 방식으로 코드가 구성되어 있다.

1. **DB connect & create table**

```cpp
connection C("dbname = diva2db user = diva2 password = 1234 \
      hostaddr = 127.0.0.1 port = 5432");
```

저장하고 싶은 Database에 연결한다.

```cpp
sql = "create table CAM_DATA(token text primary key references frame (frame_token), fileformat text, filename text);";
      // foreign key (token) references frame (frame_token)
      
      /* Create a transactional object. */
      work W(C);

      /* Execute SQL query */
      W.exec( sql );
      W.commit();
```

 json 파일 이름에 해당하는 테이블을 생성한다.

**2. json file parsing**

Server/DIVA2_DATA/YYYYMDD_0/JSON에 있는 json 파일들을 parsing한다.

**3. insert data in table**

parsing한 데이터들을 테이블에 삽입한다.

```cpp
for(int i=0; i<Cam_datas.size(); i++){
	     cout<<"for start"<<endl;
         temp1=std::string((Cam_datas[i]["token"].asString()).c_str());
         temp2=std::string((Cam_datas[i]["fileformat"].asString()).c_str());
         temp3=std::string((Cam_datas[i]["filename"].asString()).c_str());

         /* Create a transactional object. */
         work W(C);
	      std::string query_string;
         query_string.append("insert into CAM_DATA values('"); 
            
         // *****Set table*****
         query_string.append(temp1);
         query_string.append("','");
         query_string.append(temp2);
         query_string.append("','");
         query_string.append(temp3);
         query_string.append("');");
         
         /* Execute SQL query */
         W.exec(query_string);
         W.commit();
	      cout<<"for end"<<endl;
      }
```

2, 3 과정이 함께 구성되어 있다.

**4. Database 연결 해제**

```cpp
cout << "[DBStoring] cam successfully" << endl;
C.disconnect ();
```

database의 연결을 해제시켜준다.

**코드가 실행이 안될 경우**

취득된 데이터 폴더 이름이 오늘 날짜와 같은지 확인한다.

→ 오늘 날짜로 timestamp가 찍힌 폴더를 시간동기화, 저장하도록 하였기에 오늘 날짜로 폴더 이름이 되어 있는지 확인해준다.