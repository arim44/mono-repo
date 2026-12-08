# mono-repo — NestJS + Next.js 모노레포 배포 실습

**NestJS 백엔드와 Next.js 프론트엔드를 한 저장소에 두고, Azure Web App으로 각각 배포하는 구조**를 정리한 저장소입니다. 변경된 앱만 배포되도록 GitHub Actions에 `paths` 필터를 걸었고, 같은 내용을 단독 저장소·Turborepo 방식으로도 비교할 수 있게 문서로 남겼습니다.

---

## 1. 구성

| 경로 | 내용 |
|---|---|
| `be-nest/` | NestJS 11 백엔드 (TypeScript, Express 기반) — `src/app.module.ts`, `app.controller.ts`, `app.service.ts`, `main.ts`, Jest 단위·e2e 테스트 |
| `fe-next/` | Next.js 16 + React 19 프론트엔드 (App Router, `src/app/`) — `layout.tsx`, `page.tsx`, `globals.css` |
| `.github/workflows/be.yml` | `be-nest/**` 변경 시 BE 빌드·Azure Web App 배포 |
| `.github/workflows/fe.yml` | `fe-next/**` 변경 시 FE 빌드·Azure Web App 배포 |
| `mono-repo.md` | 모노레포 구성 절차와 워크플로 전문 |
| `be-poly.md`, `fe-poly.md` | NestJS / Next.js **단독 저장소** 배포 절차 |
| `turbo-repo.md` | Turborepo(`apps/api`, `apps/web`) 방식 배포 절차 |

---

## 2. 기술 스택

| 분류 | 사용 기술 |
|---|---|
| 백엔드 | NestJS 11 (`@nestjs/common`, `@nestjs/core`, `@nestjs/platform-express`), TypeScript 5.7, Jest + Supertest |
| 프론트엔드 | Next.js 16.2.12 (App Router), React 19.2.4, TypeScript, ESLint |
| 빌드 / 배포 | GitHub Actions, `actions/setup-node`(Node 24.x, npm 캐시), `actions/upload-artifact`, `azure/webapps-deploy@v3` |
| 호스팅 | Azure App Service (Web App) — BE `be-nest-har`, FE `fe-next-har` |

---

## 3. 배포 구조

### 동작 방식

- `on.push.branches: main` + `paths` 필터로 **해당 앱 폴더가 바뀐 경우에만** 워크플로가 실행됩니다.
  ```yaml
  paths:
    - 'be-nest/**'
    - '.github/workflows/be.yml'
  ```
- 저장소 Secrets: `BE_PUBLISH_PROFILE`, `FE_PUBLISH_PROFILE`(Azure 게시 프로파일), `API_URL`, `BLOB_URL`(프론트 빌드 환경변수)
- 앱서비스 시작 명령: BE `node dist/main.js`, FE `node server.js`

### FE (Next.js, standalone 빌드)

1. `npm ci` → `npm run build` (`output: 'standalone'`)
2. `.next/standalone`에는 `server.js`와 최소 `node_modules`만 들어가므로 `.next/static`과 `public`을 옆에 복사
3. `.next/standalone`을 zip으로 묶어 아티팩트 업로드 → `azure/webapps-deploy`로 배포

### BE (NestJS)

1. `npm ci` → `npm run build` → `npm prune --omit=dev`로 개발 의존성 제거
2. 워크스페이스 폴더 전체를 아티팩트로 올려 Azure Web App에 배포

> Turborepo 방식은 `turbo-repo.md`에 별도 정리했습니다. pnpm 워크스페이스에서는 심볼릭 링크 없이 담기도록 `--node-linker=hoisted`로 배포 폴더를 따로 만들고, FE는 `apps/web/server.js` 경로를 시작 명령으로 씁니다.

---

## 4. 로컬 실행

```bash
# 백엔드
cd be-nest
npm install
npm run start:dev        # http://localhost:3000

# 프론트엔드
cd fe-next
npm install
npm run dev              # http://localhost:3001
```

- BE 테스트: `npm test`, `npm run test:e2e`
- FE 린트: `npm run lint`

---

## 5. 폴더 구조

```
mono-repo/
├─ .github/workflows/
│  ├─ be.yml                # NestJS → Azure Web App
│  └─ fe.yml                # Next.js → Azure Web App
├─ be-nest/
│  ├─ src/                  # app.module.ts, app.controller.ts, app.service.ts, main.ts
│  ├─ test/                 # e2e 테스트
│  ├─ package.json
│  └─ tsconfig.json
├─ fe-next/
│  ├─ src/app/              # layout.tsx, page.tsx, globals.css
│  ├─ public/
│  ├─ next.config.ts
│  └─ package.json
├─ mono-repo.md             # 모노레포 배포 절차
├─ be-poly.md               # NestJS 단독 배포
├─ fe-poly.md               # Next.js 단독 배포
└─ turbo-repo.md            # Turborepo 배포
```
