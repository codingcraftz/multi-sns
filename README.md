# Multi-SNS Hub

Threads · Instagram (비즈니스)를 한 화면에서 관리하는 로컬 웹앱.

> 네이버 블로그 글쓰기 API는 2020년 5월 종료되어 공식 API로는 포스팅 불가능.
> 추후 필요 시 별도 Playwright 워커로 확장 고려.

## 로컬 구동 (처음 한 번)

```bash
# 1. 의존성 설치
pnpm install

# 2. 인프라 기동 (postgres, redis, minio)
docker compose up -d

# 3. 환경변수 설정
cp .env.example .env
# TOKEN_ENC_KEY 생성
echo "TOKEN_ENC_KEY=$(openssl rand -base64 32)" >> .env
# AUTH_SECRET 생성
echo "AUTH_SECRET=$(openssl rand -base64 32)" >> .env

# 4. DB 마이그레이션 생성 + 적용
pnpm db:generate
pnpm db:migrate

# 5. 앱 실행
pnpm dev
```

열기: <http://localhost:3333>

## 외부 접근 (OAuth 콜백 / 웹훅 테스트)

`http://localhost` 은 Meta·네이버 콘솔에 등록 불가. cloudflared 터널 필요:

```bash
cloudflared tunnel --url http://localhost:3333
```

출력된 `https://xxxxx.trycloudflare.com` 을 `.env` 의 `PUBLIC_TUNNEL_URL` 에 넣고 Meta 개발자 콘솔의 Redirect URL 에도 같은 값 등록:

- Meta: `{PUBLIC_TUNNEL_URL}/api/connect/threads/callback`, `.../instagram/callback`

## 개발자 앱 준비

### Meta (Threads + Instagram 공용)
1. <https://developers.facebook.com/apps> 에서 앱 생성
2. Threads 제품 추가 → 스코프: `threads_basic`, `threads_content_publish`, `threads_manage_replies`
3. Instagram 제품 추가 (Business Login) → 스코프: `instagram_business_basic`, `instagram_business_content_publish`, `instagram_business_manage_comments`, `instagram_business_manage_messages`
4. App Review 전까진 본인 + 등록된 테스트 유저만 연결 가능
5. `META_APP_ID`, `META_APP_SECRET` 을 `.env` 에 기입

## 수동 검증 체크리스트

- [ ] `docker compose up -d` 후 `docker compose ps` 에서 3개 컨테이너 healthy
- [ ] 로그인 → 대시보드 접근 가능
- [ ] Settings → Threads 연결 → 사이드바에 계정 표시
- [ ] Settings → Instagram 연결 → 사이드바에 계정 표시
- [ ] Compose → 텍스트 게시 (Threads)
- [ ] Compose → 이미지 업로드 후 게시 (Instagram)
- [ ] `posts` 테이블에서 status=published 확인
- [ ] `social_accounts.access_token_enc` 가 평문 아닌 암호문인지 확인

## 구조

```
apps/
  web/            Next.js 15 App Router (UI + API routes + OAuth + webhooks)
  worker/         (Phase 2+) BullMQ 워커 — 예약 게시, 토큰 갱신
packages/
  db/             Drizzle schema + migrations
  providers/      Threads / Instagram API 래퍼
  core/           토큰 암호화, S3/MinIO presigned upload
```

## Phase

- **Phase 1 (현재)**: 계정 연결 + 즉시 게시
- Phase 2: 예약 게시 + 토큰 자동 갱신
- Phase 3: DM/댓글 통합 인박스
- Phase 4: SaaS 전환 (멀티 유저, App Review, 과금)
# multi-sns
