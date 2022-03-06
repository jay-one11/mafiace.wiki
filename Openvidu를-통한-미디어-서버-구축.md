# openVidu

화상채팅 기능을 쉽게 추가할 수 있도록 해주는 오픈소스 플랫폼. 웹 RTC 미디어 서버를 구현하는 데 소모되는 리소스를 절약해주기 때문에 빠르게 실시간 화상채팅을 구현할 수 있다.

Kurento 미디어 서버를 한번 더 래핑하여 구현하였기 때문에 사용자는 내부 구현을 전혀 몰라도 되고 여러 API를 제공하기 때문에 클라이언트에서 코드를 손쉽게 커스터마이징할 수 있다.

<br>

![image](https://user-images.githubusercontent.com/73393475/156933873-2ff3a67f-b5a8-4802-aa9a-dfe0fcc6e273.png)
<br>

Back-End에서는 세션/토큰 등 화상채팅을 관리한다. 공식 홈페이지에 있는 코드들 그냥 가져다 쓰면 된다.

Front-End에서는 OpenVidu Browser 라이브러리를 사용해 화상채팅 생성, 참여 등을 이용할 수 있고 커스터마이징을 손쉽게 할 수 있다.

<br>

<br>

# openVidu 미디어 서버 구축

1. 먼저 docker와 docker-compse가 설치되어 있어야 한다.

2. 다음 명령어로 openVidu server를 설치한다. /opt 디렉터리에 설치가 권장된다.

``` bash
curl https://s3-eu-west-1.amazonaws.com/aws.openvidu.io/install_openvidu_latest.sh | bash
```


3. .env를 열어 DOMAIN_OR_PUBLIC_IP, OPENVIDU_SECRET, CERTIFICATE_TYPE을 설정해준다. 인증타입 같은 경우에는 selfsigned, owncert, letsencrypt이 있는데 selfsigned은 배포에는 권장되지 않고, owncert는 인증서파일이 있어야한다. 도메인이 있다면 letsencrypt로 하면 됨.

``` bash
   cd /opt/openvidu
   vi .env
```

![image](https://user-images.githubusercontent.com/73393475/156933878-5885a7f7-bf4d-4ccf-84eb-79402fb9fddc.png)
4. 로컬에서 도메인 접속 확인과 미디어 서버 세션 테스트
![image](https://user-images.githubusercontent.com/73393475/156933884-29c865ac-c83b-4c74-bcd8-193e75239eee.png)  
![image](https://user-images.githubusercontent.com/73393475/156933890-5566177e-14cf-4bd0-a5a4-e38c03eec984.png)
<br>

<br>

참고: https://docs.openvidu.io/en/stable/deployment/ce/on-premises/