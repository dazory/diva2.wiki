# Server 

# Server 주요 기능


- (Data Processing)Mobile Platform으로부터 수신한 데이터를 시간동기화 및 데이터 가공
- (Data Storing)가공된 데이터를 DB에 저장

<br/>

**코드가 실행이 안될 경우**

취득된 데이터 폴더 이름이 오늘 날짜와 같은지 확인한다.

→ 오늘 날짜로 timestamp가 찍힌 폴더를 시간동기화, 저장하도록 하였기에 오늘 날짜로 폴더 이름이 되어 있는지 확인해준다.