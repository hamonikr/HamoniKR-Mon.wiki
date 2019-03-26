## ※ 해당 기능은 Grafana 6.0 버전 이상에서 사용 가능합니다.

## 1. grafana.ini 설정 변경(gmail smtp 예시)
```
[smtp]
enabled = true
host = smtp.gmail.com:587
user = 메일주소@gmail.com
# If the password contains # or ; you have to wrap it with trippel quotes. Ex """#password;"""
password = """비밀번호"""
;cert_file =
;key_file =
;skip_verify = false
from_address = 발송메일주소
from_name = Grafana
# EHLO identity in SMTP dialog (defaults to instance_name)
;ehlo_identity = dashboard.example.com
```


## 2. gragana 메일 설정
1. HamoniKR-Mon 에 접속합니다.<br/>
2. 좌측 **Alerting** 을 클릭한 뒤 **Notification channels** 을 클릭 합니다.<br/>
3. 다음과 같은 화면을 확인할 수 있습니다. **New channel** 을 클릭합니다.<br/>
![](/ivsteam/Hamonikr_down/blob/master/images/HamoniKR-MON/HamoniKR-Mon_001.png?raw=true)

4. 다음의 이미지를 참고하여 해당 부분을 입력합니다.<br/>
작성이 완료되면 하단의 **'Send Test'** 를 클릭하여 메일이 제대로 발신되는지 확인합니다.<br/>
만약 발송이 되지 않을 경우 **'grafana.ini'** 설정을 확인해 보시기 바랍니다.<br/>
![](/ivsteam/Hamonikr_down/blob/master/images/HamoniKR-MON/HamoniKR-Mon_002.png?raw=true)
<br/>
<br/>

## 3. 알림 설정
1. 알림설정을 위한 판넬을 만들도록 하겠습니다. 새로운 보드를 생성 합니다.<br/>
![](/ivsteam/Hamonikr_down/blob/master/images/HamoniKR-MON/HamoniKR-Mon_003.png?raw=true)
2. 위와 같은 화면이 나타날 것입니다.<br/>
**'Choose Visualization'** 을 클릭합니다.
