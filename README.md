# slotlock-gateway

SlotLock 서비스의 **입구(리버스 프록시)** 입니다. 브라우저 요청을 80 포트 하나로 받아서
주소에 따라 백엔드(`api`)나 프론트엔드(`web`) 컨테이너로 전달합니다.

## 왜 따로 있나요?

예전에는 프론트(web) 컨테이너 안의 nginx가 `/api` 요청까지 백엔드로 넘겨줬습니다.
그러면 프론트와 백엔드가 한 묶음이어야 해서 레포를 나눌 수 없습니다.

이제는 이 gateway가 길 안내만 담당하고, 모든 컨테이너는 공용 네트워크 `slotlock-net`에서
**서비스 이름**으로 서로를 찾습니다. 그래서 레포가 달라도 이 네트워크에 붙기만 하면 연결됩니다.

```text
브라우저 ──▶ :80  gateway (이 레포)
                    ├─ /api/*, /health ──▶ slotlock-backend-api-1:8000
                    └─ / (그 외 전부)   ──▶ slotlock-frontend-web-1:3000

           └──────────── 모두 slotlock-net 네트워크 안 ────────────┘
```

## 라우팅

| 경로 | 전달 대상 | 비고 |
| --- | --- | --- |
| `/api/*` | `slotlock-backend-api-1:8000` | 백엔드 API. 경로를 그대로 전달 |
| `/health` | `slotlock-backend-api-1:8000` | 백엔드 헬스체크 |
| `/` (그 외 전부) | `slotlock-frontend-web-1:3000` | 프론트엔드 화면 |

Swagger 문서(`/docs`)는 gateway를 거치지 않습니다. `http://localhost:8000/docs`로 직접 접속합니다.

## 파일 구성

| 파일 | 역할 |
| --- | --- |
| `docker-compose.yml` | nginx 컨테이너 1개 실행, 80 포트 공개, `slotlock-net` 연결 |
| `conf.d/default.conf` | 라우팅 규칙 (위 표의 내용) |

## 로컬에서 실행하기

두 레포를 **같은 폴더 안에 나란히** 받아 둡니다.

```text
팀과제/
├── slotlock-backend/
├── slotlock-frontend/
└── slotlock-gateway/      ← 이 레포
```

```bash
# 1. 공유 네트워크 생성 (PC당 처음 한 번만)
docker network create slotlock-net

# 2. 서비스 실행
cd slotlock-backend
docker compose up -d --build

cd ../slotlock-frontend
docker compose up -d --build

# 3. gateway 실행
cd ../slotlock-gateway
docker compose up -d
```

브라우저에서 **<http://localhost>** 로 접속합니다. (예전 주소 `localhost:3000`은 더 이상 쓰지 않습니다.)

정상인지 확인:

```bash
docker compose ps                  # gateway가 Up 인지
curl http://localhost/health       # {"status":"ok","service":"slotlock"}
```

### 80 포트를 이미 쓰고 있다면

이 폴더에 `.env` 파일을 만들고 다른 포트를 적은 뒤 다시 실행합니다. (Windows·Linux 공통)

```env
GATEWAY_PORT=8080
```

```bash
docker compose up -d     # → http://localhost:8080
```

`.env`는 `.gitignore`에 포함되어 있어 Git에 올라가지 않습니다.

## 팀 서버 배포

서버에는 `~/slotlock-gateway`에 clone되어 있습니다. 접속 주소는 `http://192.0.2.5` 입니다.

설정을 바꿨을 때만 반영하면 됩니다. **api·web이 재배포되어도 gateway는 다시 띄울 필요가 없습니다.**

```bash
cd ~/slotlock-gateway
git pull
docker compose up -d
docker compose exec gateway nginx -s reload   # 설정 파일만 바뀐 경우
```

서버의 GitHub 접근은 이 레포 전용 배포 키(읽기 전용)를 씁니다. 서버에서 새로 clone해야 하면 SSH 별칭 `github-gateway`를 사용합니다.

```bash
git clone git@github-gateway:sogang-devops/slotlock-gateway.git
```

## 라우팅 규칙 바꾸기

1. `conf.d/default.conf` 수정
2. 문법 검사 후 반영

```bash
docker compose exec gateway nginx -t          # "syntax is ok" 확인
docker compose exec gateway nginx -s reload   # 재시작 없이 반영
```

## 분리 레포 연결 규칙

프론트·백엔드 compose는 공용 네트워크에 연결하고, gateway가 참조하는 고정 컨테이너 이름을 유지합니다.

1. 백엔드 compose 프로젝트 이름은 `slotlock-backend`, API 서비스는 `api`(8000)여야 합니다.
2. 프론트 compose 프로젝트 이름은 `slotlock-frontend`, web 서비스는 `web`(3000)이어야 합니다.
3. 공용 네트워크 연결:

```yaml
networks:
  default:
    name: slotlock-net
    external: true
```

## 문제 해결

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| `network slotlock-net declared as external, but could not be found` | 공유 네트워크가 없음 | `docker network create slotlock-net` |
| `Bind for 0.0.0.0:80 failed: port is already allocated` | 80 포트를 다른 프로그램이 사용 중 | 위의 [80 포트를 이미 쓰고 있다면](#80-포트를-이미-쓰고-있다면) 참고 |
| 화면이나 API가 `502 Bad Gateway` | 분리된 API 또는 프론트 컨테이너가 꺼져 있음 | 각 레포에서 `docker compose ps`로 확인 후 실행 |
| 이전 화면이 계속 보임 | gateway가 구 monorepo의 `web:80`을 바라봄 | 이 레포의 최신 설정을 적용하고 nginx를 reload |
| `localhost/docs`에 Swagger 대신 SlotLock 화면이 뜸 | Swagger는 gateway 라우팅 대상이 아님 (프론트로 전달됨) | `http://localhost:8000/docs` |

로그 확인:

```bash
docker compose logs gateway --tail=50
```

## 참고

- 2번(서비스)과 3번(gateway)은 순서가 바뀌어도 됩니다. 대상이 아직 없으면 502를 돌려주다가 뜨는 즉시 연결됩니다.
- gateway는 요청마다 Docker DNS(`127.0.0.11`)로 `api`, `web`의 주소를 다시 조회합니다. 그래서 컨테이너가 재생성되어 IP가 바뀌어도 그대로 동작합니다.
- 설정에 있는 `X-Slotlock-Gateway` 헤더는 무한 루프 방지용이니 지우지 마세요. `web`은 실제 최상위 도메인(.web)과 이름이 같아서, web 컨테이너가 꺼져 있으면 외부 DNS가 루프백 주소를 돌려주고 gateway가 자기 자신에게 요청을 보내게 됩니다.
