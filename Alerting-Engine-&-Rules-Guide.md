# 알림설정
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



## 3. 알림 설정
























