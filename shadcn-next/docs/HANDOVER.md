# 테스트폰 대여 보드 인수인계

2026-11-23 기준. 설치·명령어 세부는 [README](../README.md), 서버 전환 설계는 [docs/superpowers/specs](superpowers/specs/2026-10-14-internal-network-storage-design.md)에 있다. 이 문서는 "지금 어떻게 돌아가고 있고, 무엇을 알고 넘겨받아야 하는가"를 정리한다.

## 한눈에 보기

| 항목 | 값 |
|---|---|
| 저장소 | https://github.com/topeanut/-almighty-test-phone (**공개 저장소**) |
| 운영 브랜치 | `server` (사내망 서버). `main`은 Vercel 롤백용으로 건드리지 않는다 |
| 앱 위치 | `shadcn-next/` (Next.js 16, React 19, Tailwind v3, better-sqlite3) |
| 서버 맥 체크아웃 | `~/test-phone-server/shadcn-next` (`server` 브랜치 worktree) |
| 프로세스 | pm2 앱 `test-phone`, 포트 3100, 재부팅 시 자동 기동(`pm2 startup` + `pm2 save` 완료) |
| DB | `~/test-phone-data/test-phone.db` (SQLite, WAL) |
| 접속 | `http://192.168.2.102:3100` (아래 "알려진 문제" 참고) |
| 로그 | `shadcn-next/logs/out.log`, `logs/err.log`, 또는 `pm2 logs test-phone` |

## 화면 구성

- 헤더: 플랫폼 필터(안드로이드/아이폰), 테스트폰 잠금 해제 코드 복사 버튼, 다크/라이트 전환(기본 다크, `localStorage` 키 `test-phone-theme`)
- 대여 가능한 폰 타일 → "대여 중" 목록. 대여 행은 대여 일수만큼 하루 한 단계씩 빨갛게 진해진다(`src/lib/loan-age.ts`)
- 대여자 검색, 최근 대여자, "나" 지정(브라우저별 `localStorage`, `src/lib/me.ts`)
- 롤링 배너(응원 문구) 추가·삭제, 금칙어 필터(`src/lib/banned-words.ts`)
- 하단: 대여자 관리(추가·삭제)
- PWA: iPad Safari 공유 → 홈 화면에 추가하면 앱처럼 열린다(`src/app/manifest.ts`, `icon.tsx`, `apple-icon.tsx`)

## 코드 지도

| 무엇을 바꾸려면 | 어디를 |
|---|---|
| 기기 추가·사진·모델명 | `src/lib/phones.ts` (`PHONES` 배열), 사진은 `public/devices/trimmed/` |
| 잠금 해제 코드 | `src/app/page.tsx` 상단 코드 목록 |
| 화면 레이아웃 | `src/app/page.tsx`, `src/components/*` |
| API | `src/app/api/{state,borrowers,phones,banner}/route.ts`, 공통 처리 `src/lib/api-server.ts` |
| DB 스키마·쿼리 | `src/lib/db.ts` (테이블: `borrowers`, `phone_states`, `banner_messages`) |
| 대여 상태 규칙 | `src/lib/phone-state.ts` (장기 대여 기준 `LONG_LOAN_DAYS`) |

대여자·대여 상태·배너는 모두 DB에 있다. 기기 목록만 코드(`phones.ts`)에 있으므로 기기를 바꾸면 배포가 필요하다.

## 배포 절차

서버 맥에서, 변경이 `server` 브랜치에 올라간 뒤:

```bash
cd ~/test-phone-server/shadcn-next
git pull
npm install
npm run lint && npx tsc --noEmit && npx vitest run
npm run build
pm2 restart test-phone
```

PR은 `server` 브랜치를 base로 받는다. `vercel.json`이 `server` 브랜치의 Vercel 자동 배포를 꺼 두었다.

## 데이터 주의사항

- 배너 기본 문구 시드는 DB의 `PRAGMA user_version`이 0일 때만 한 번 들어가고 1로 바뀐다. 운영 DB는 1로 맞춰져 있다. 새 DB를 만들면 기본 문구가 들어가는 게 정상이다.
- DB를 직접 고칠 때는 먼저 복사본을 만든다: `sqlite3 ~/test-phone-data/test-phone.db ".backup /tmp/tp-backup.db"`
- **자동 백업이 현재 설치되어 있지 않다.** README "데이터·백업" 절의 launchd 설치를 아직 하지 않았고 `~/test-phone-data/backup/`도 없다. 넘겨받으면 가장 먼저 설치를 권한다.

## 알려진 문제

1. **`.local` 주소가 안 된다.** README의 `http://ljhs-MacBook-Pro.local:3100`은 2026-11 현재 응답하지 않는다. 서버 맥이 자기 호스트명을 mDNS로 광고하지 않는 상태다(다른 기기 `.local`은 정상 조회됨).
   - 시도해서 효과가 없던 것: `sudo killall mDNSResponder`, 재부팅, 프린터용 보조 IP 별칭 제거.
   - 아직 안 해본 것: `sudo scutil --set LocalHostName <새이름>`으로 호스트명을 바꿔 재등록.
   - 당분간은 IP 주소로 접속한다. IP가 DHCP로 바뀔 수 있으니 인프라에 DHCP 예약을 요청하는 것이 확실하다.
2. **서버 맥 en0에 IP가 두 개 붙어 있다.** `/Library/LaunchDaemons/com.ljh.flexwork-printer-alias.plist`가 5분마다 `192.168.1.243/24` 별칭을 붙인다(5층 프린터용, 앱과 무관). 서버 맥을 바꾸면 신경 쓰지 않아도 된다.
3. **공개 저장소다.** 잠금 해제 코드가 `page.tsx`에 들어 있어 외부에서도 보인다. 신경 쓰이면 저장소를 비공개로 돌리거나 코드를 환경변수로 옮긴다.
4. **인증이 없다.** 사내망 누구나 대여·반납·대여자 삭제를 할 수 있다.

## 서버 맥을 바꿀 때

1. 새 맥에 Node 24와 pm2 설치, README "서버 실행" 절대로 worktree를 Desktop/Documents/Downloads 밖에 만든다(macOS TCC 때문에 재부팅 후 pm2가 못 읽는다).
2. 옛 맥에서 `pm2 stop test-phone` 후 DB를 복사: `sqlite3 ~/test-phone-data/test-phone.db ".backup /tmp/test-phone.db"` → 새 맥 `~/test-phone-data/test-phone.db`
3. 새 맥에서 `pm2 start ecosystem.config.cjs && pm2 startup && pm2 save`, 백업 launchd 설치.
4. 실제로 재부팅해서 자동 기동을 확인하고, iPad 홈 화면 바로가기를 새 주소로 다시 만든다.

## 되돌리기

`main`이 Vercel에 옛 localStorage 버전으로 배포되어 있다. iPad에서 Vercel 주소를 홈 화면에 다시 추가하고 `pm2 stop test-phone`. 두 버전은 대여자 명단을 공유하지 않는다.

## 기여

- 운영·서버 전환: topeanut (LEE JEONG HAN)
- UI 개선 PR #2, #3: Imjungjuna (Lim Jungjun)
