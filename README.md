# Car Shuttle App  
어르신 송영관리 오픈소스 플랫폼

**Car Shuttle App**은 어르신 주간보호센터의 **송영(등원/하원) 업무**를 표준화하고,  
엑셀/카톡/수기로 운영되던 송영표를 **웹/모바일 기반으로 관리**할 수 있게 해 주는 오픈소스 프로젝트입니다.

- 어르신별 송영 요일/노선 관리
- 차량/기사/동승자 배정
- 일자별 실제 운행(Trip) 생성
- 기사/동승자 모바일(PWA)에서 **승차/하차 체크**
- 송영 계획을 **엑셀로 업로드/다운로드**

## 폴더 구조

```text
car-shuttle-app/
├─ backend/         # NestJS API 서버
├─ admin-web/       # 관리자 웹(React)
├─ driver-pwa/      # 기사/동승자용 PWA
├─ docker-compose.yml
├─ .devcontainer/
└─ .github/
```

## 로컬 실행 방법

```bash
docker compose up --build
```

- Backend API: http://localhost:3000  
- Admin Web: http://localhost:8080  
- Driver PWA: http://localhost:8081  
