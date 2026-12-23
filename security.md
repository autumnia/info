
# IDS ( Intrusion Detection System )

## 종류
```
Host based IDS
Network based IDS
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

## Snort 설치
```
  sudo apt update
  sudo apt install snort

  Sniffer Mode      : snort -v
  Packet Logger Mode: snort -dev -l ./log

  
```
