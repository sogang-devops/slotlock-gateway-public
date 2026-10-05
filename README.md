# slotlock-gateway

SlotLock 서비스의 진입점(리버스 프록시)입니다. 80 포트 하나로 들어온 요청을
`devops-team-project`의 `api`, `web` 컨테이너로 나눠 보냅니다.

## 라우팅

| 경로 | 전달 대상 | 비고 |
| --- | --- | --- |
| `/api/*` | `api:8000` | 백엔드 API (경로 그대로 전달) |
| `/health` | `api:8000` | 백엔드 헬스체크 |
| `/` (그 외 전부) | `web:80` | 프론트엔드 정적 파일 |

`api`, `web`은 `slotlock-net` 네트워크 안의 **서비스 이름**입니다.
다른 레포에서 서비스를 띄울 때도 이 이름과 포트(`api` 8000, `web` 80)만 지키면 됩니다.

## 실행 순서

> **네트워크를 먼저 만들어야 합니다.** 없으면 두 레포 모두 `network slotlock-net declared as external, but could not be found` 오류로 실행되지 않습니다.

```bash
# 1. 공유 네트워크 생성 (머신당 한 번만)
docker network create slotlock-net

# 2. 서비스 실행 (devops-team-project 폴더에서)
docker compose up -d --build

# 3. gateway 실행 (이 폴더에서)
docker compose up -d
```

브라우저에서 <http://localhost> 로 접속합니다. 헬스체크: <http://localhost/health>

80 포트가 이미 사용 중이면 다른 포트로 띄울 수 있습니다.

```bash
GATEWAY_PORT=8080 docker compose up -d   # http://localhost:8080
```

## 참고

- 2번과 3번은 순서가 바뀌어도 됩니다. api/web이 아직 없으면 gateway는 502를 돌려주다가, 뜨는 즉시 연결됩니다.
- Jenkins가 api를 재배포해도 gateway는 다시 띄울 필요가 없습니다 (Docker DNS로 매번 새로 조회).
- `conf.d/default.conf`를 수정한 뒤에는 `docker compose exec gateway nginx -s reload`로 반영합니다.
