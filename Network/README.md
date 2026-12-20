# Network (컴퓨터 통신)

네트워크를 공부하면서 주차별로 정리한 기록

- 교재: 『컴퓨터 네트워크』
- 실습 환경: Wireshark, Cisco Packet Tracer, Windows PowerShell / CMD

각 주차는 두 파일로 나뉜다.
- `weekNN.md`: 개념 요약
- `weekNN-deep-dive.md`: 실제로 틀렸던 것 → 처음 생각 → 원리 → 깨달음

## 실습

- [Packet Tracer 실습](Packet-Tracer) — 라우터·스위치를 직접 연결하고 설정해 본 기록 (Inter-VLAN 라우팅 등)

## 주차별 목차

| 주차 | 주제 | 교재 | 헷갈린 것 & 해결 |
|---|---|---|---|
| [1주차](week01.md) | 네트워크 구성요소, 패킷, 주소 3종(MAC·IP·포트), OSI 7계층, 캡슐화 | 1장 | [deep-dive](week01-deep-dive.md) |
| [2주차](week02.md) | 회선/패킷 교환, 대역폭/처리량, 지연 4종·지터, ISP/IX/CDN, 진단 명령어 | 1장 | [deep-dive](week02-deep-dive.md) |
| [3주차](week03.md) | 응용 계층, 소켓, P2P, DNS(캐시·TTL·리졸버·레코드), URL, HTTP 기본·쿠키/세션 | 2장 | [deep-dive](week03-deep-dive.md) |
| [4주차](week04.md) | 웹 캐시(ETag·304), HTTPS/TLS(인증서·DH·SNI), HTTP/1.1→2→3(QUIC), 이메일 | 2장 | [deep-dive](week04-deep-dive.md) |
| [5주차](week05.md) | 전송 계층, 포트 범위, 다중화/역다중화, 5-튜플, UDP 헤더·체크섬, TCP vs UDP | 3장 | [deep-dive](week05-deep-dive.md) |
| [6주차](week06.md) | TCP 헤더, 3-way/4-way 핸드셰이크, Seq/ACK·재전송, 흐름 제어(rwnd)·혼잡 제어(cwnd) | 3장 | [deep-dive](week06-deep-dive.md) |
| [7주차](week07.md) | 네트워크 계층(포워딩/라우팅), IPv4 헤더·TTL·ICMP, MTU·단편화, 서브넷 계산·CIDR·VLSM, LPM, ARP·DHCP·NAT | 4장 | [deep-dive](week07-deep-dive.md) |
| [8주차](week08.md) | 패킷트레이서 ping 흐름(ARP 브로드캐스트/유니캐스트, ARP 테이블), PDU 캡슐화, 홉마다 바뀌는 MAC, STP·CDP·DTP, ipconfig·오류 문구 | 4장 실습 | [deep-dive](week08-deep-dive.md) |
| [9주차](week09.md) | 라우터 2대 스태틱 라우팅, MAC·이더넷 프레임, CRC/FCS·ARQ, 허브/스위치·충돌/브로드캐스트 도메인, STP, CSMA/CD·CA, VLAN·802.1Q·트렁킹, PoE·VXLAN | 4장 실습·5장 | [deep-dive](week09-deep-dive.md) |
| [10주차](week10.md) | 물리 계층, 신호(진폭·주파수·위상)·라인 코딩, 대역폭·비트율·처리량·지연, 심볼율·SNR·BER·dB, 감쇠·지터·아이 다이어그램 | 6장 | [deep-dive](week10-deep-dive.md) |
| [11주차](week11.md) | 매체 선택 기준, 꼬임선(UTP·FTP·STP)·동축·광섬유(멀티/싱글)·무선, NIC, 리피터·허브·컨버터·모뎀, FTTH·PON·ONT, CIA | 6장·7장 | [deep-dive](week11-deep-dive.md) |
| [12주차](week12.md) | 해시(SHA-256), HMAC, 전자서명, HMAC vs 전자서명, 인증서·PKI(루트·중간 CA) | 7장 | [deep-dive](week12-deep-dive.md) |
| [13주차](week13.md) | 대칭키 vs 공개키, HTTPS 하이브리드, MFA, 패스키(FIDO2), RSA·ECC, 쇼어·그로버, 양자내성 암호(ML-KEM·ML-DSA) | 7장 | [deep-dive](week13-deep-dive.md) |
