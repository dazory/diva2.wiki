# DIVA2 Mobile & Ground Station

#### 경로 수정

- mainwindow.cpp

  void sensing_start() : 센싱 실행파일 경로

  void Display_Frame_Datas() : cur_dir (pcd와 jpg 파일 저장된 경로)

  bool setting_DB() : postgreSQL 연결 관련 	

  void start_algorithm() : 알고리즘 테스트 파일 경로

- send_file.exp & recv_file.exp

  주행데이터 저장된 서버 경로

- map.html

  /var/lib/tomcat/webapps/ROOT 에 복사

  

#### Streaming

![image-20210703054134313](https://user-images.githubusercontent.com/60495897/124346046-8e054280-dc17-11eb-9a25-1d2543e6f4d5.png)


(1)센서 선택 -> (2)Initializing -> (3)Live Streaming -> (4)주행 완료 후 Streaming End

![image-20210703063109107](https://user-images.githubusercontent.com/60495897/124346071-bc831d80-dc17-11eb-8cad-bcbd6ac4f05d.png)


##### GPS : 현재 위치, 주행한 경로, 도로명주소, 위도&경도, 수신율

##### IMU : xyz축 가속도(G, 소수점 셋째자리 반올림), roll&pitch (Degree) 실시간 그래프

##### CAN : 속력(km/h), 기어, 방향지시등, 핸들각도(Degree)



- xxx_delay.csv 파일에 센서별 전송 지연 기록
- Send Data -> 저장된 주행데이터 서버로 전송



#### Playback

![image-20210703062243731](https://user-images.githubusercontent.com/60495897/124346064-b3924c00-dc17-11eb-8c96-1837a508cb01.png)


- (1)센서 선택 -> (2)Initializing -> (3)Get Log -> (4)날짜별 주행데이터 선택 -> (5)Download -> (6)Scene 선택 -> (7)Play