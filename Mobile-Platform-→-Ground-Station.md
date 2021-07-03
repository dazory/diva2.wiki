Mobile Platform과 Ground Station(s) 모두 VPN server에 접속하여 

# VPN Setting

서로 다른 네트워크 망에 있는 Mobile Platform과 Ground Station을 연결하기 위해 OpenVPN을 사용하여 가상 사설망(Virtual Private Network)를 만들었다. 

`OpenVPN` : OpenVPN Technologies, Inc. 에서 제작하여 배포하는오픈소스 VPN

OpenVPN설치방법과 서버, 클라이언트 생성은 아래 링크를 참고한다.

- 간단한 설치 : [https://www.cyberciti.biz/faq/ubuntu-18-04-lts-set-up-openvpn-server-in-5-minutes/](https://www.cyberciti.biz/faq/ubuntu-18-04-lts-set-up-openvpn-server-in-5-minutes/)

      +) client to client : server.config에 다음을 추가한다.

```cpp
...
push "route 10.8.0.0 255.255.255.0"
...
```

- custom 설치 : [https://kkastory.tistory.com/13](https://kkastory.tistory.com/13)

⇒ VPN server에 접속할 때 password를 입력하게 하는 등 간단한 설치방법보다 다양하게 설정할 수 있다.

### OpenVPN server 실행 및 종료

- 실행

```cpp
sudo systemctl start openvpn-server@server.service

or

sudo systemctl start openvpn@server
```

- 동작여부 확인

```cpp
sudo systemctl status openvpn-server@server.service

or

sudo systemctl status openvpn@server
```

- 종료

```cpp
sudo systemctl stop openvpn-server@server.service

or

sudo systemctl stop openvpn@server
```

### .ovpn 전송

**sftp**등을 이용하여 서버에서 만든 key를 다운받는다. 

### OpenVPN client 접속

.ovpn을 다운받은 폴더로 이동 후 아래 명령어를 실행하여 VPN서버에 접속한다.

*not permitted ... ⇒ sudo로 실행한다.*

```cpp
openvpn --config (your_file_name_here).ovpn
```

`Initialization Sequence Completed`가 뜨면 연결이 완료된 것으로 새로운 터미널을 열어서 사용한다.

### VPN연결 확인

1. `ifconfig` 로 tun0 ip 확인한다. *ex) 10.8.0.x*
2. `ping` 을 10.8.0.1(server)로 보내 VPN서버와 연결이 잘 되었는지 확인한다. 

### client-to-client 연결확인

`ping` 을 Ground Station혹은 Mobile Platform에 해당하는 IP주소(10.8.0.x)로 보내 패킷을 받는지 확인한다.

# Ground Station address setting

```cpp
void gpsThread::run() {

zmq::context_t ctx(1);
zmq::socket_t gps_sub(ctx, ZMQ_SUB);
gps_sub.connect("tcp://10.8.0.8:5563");

...
}
```