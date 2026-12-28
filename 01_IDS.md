
# IDS ( Intrusion Detection System )

## 종류
```
HIDS ( Host based IDS )
NIDS ( Network based IDS )
```

## 방식
```
시기니처기반
이상탐지 기반
```

## 동작원리 및 단계
```
데이터수집 ==> 분석 ==> 탐지 ==> 경고 및 대응
```

## 툴 종류
```
  Snort     : 오픈소스 기반 네트워크   
  Suricata  : 고성능 네트워크
  OSSSEC    : 호스트기반
  Zeek      : 네트워크 분석 중심
```

## Snort 
### 장단점
```
 장점: 무료, 교육용, 자유로운 커스터마이징
 단점: 대규모 네트워크에서 성능저하,  규칙이 최신 상태로 유지되야함, 설정 잘못시 오류발생 가능
```

### 설치
```
  sudo apt update
  sudo apt install snort

  Sniffer Mode      : snort -v
  Packet Logger Mode: snort -dev -l ./log
  NIDS Mode          : snort -c /etc/snort/snort.conf
```
### 설정파일
```
  var HOME_NET 192.168.1.0/24
  var EXTERNAL_NET any

  include $RULE_PATH/local.rules
```

### 설정파일구조
```
  output alert_fast: alerts.txt
```

### 규칙의 기본구조
```
  Ping 탐지 규칙
  Ping: alert icmp any any -> any any ( msg: "ping detected": sid: 1000001; ) 

  FTP 로그인 시도 탐지
  alert tcp any any -> any 21 ( msg: "FTP Login Attempt": sid: 1000002; ) 

  DNS 요청 탐지
  alert udp any any-> any 53 ( msg: "DNS query Dectected": sid: 1000003; ) 

  포트스캔 탐지
  alert tcp any any-> any any ( flags::S; 'msg: "Port Scan Dectected": sid: 1000004; ) 
```

### 규칙 테스트 실행
```
  snort -c /etc/snort/snort.conf -A console   <= 탐지된 이벤트가 콘솔 및 로그 파일에 출력

  ping 8.8.8.8
  nmap -sS 192.168.1.1
```
