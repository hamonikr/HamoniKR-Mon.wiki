![HarmoniKR-Mon](https://github.com/ivsteam/ivsteam.github.io/blob/master/img/server_client.png)

여러대의 서버를 대상으로 한 곳에서 모니터링을 하고 싶은경우에는 시스템 정보를 수집하는 collectd 를 서버와 클라이언트 통신이 가능하도록 설정해야 합니다. 설정변경은 배포한 파일 중 collectd.conf 파일을 변경하여 적용할 수 있습니다.

1) 서버로 사용하는 곳에서 구동하는 collectd.conf 파일에서 network 섹션의 내용에 Listen 부분을 아래와 같이 수정해줍니다. 
````
<Plugin network>
#       # client setup:
        Server "127.0.0.1" "25826"
#       # server setup:
        Listen "0.0.0.0" "25826"
</Plugin>
````

2) 모니터링 대상 클라이언트의 collectd.conf 파일에서 networks 섹션을 다음과 같이 중앙 모니터링 서버의 IP로 입력해 줍니다.
````
<Plugin network>
#       # client setup: 000.000.000.000 -> server ip
        Server "000.000.000.000" "25826"
</Plugin>
````

서버와 클라이언트에서 통신이 가능하도록 25826 포트를 방화벽 정책에서 허용하고 각각의 서버에서 docker-compose 를 이용하여 패키지를 재실행하면 중앙의 모니터링 서버에서 각각의 서버를 모니터링 할 수 있습니다.

