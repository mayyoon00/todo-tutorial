# Todo Tutorial

[Claude Code Playbook](https://docs.claude-hunt.com) 강의에서 작은 할 일 앱을 직접 만들어 보며 Claude Code 쓰는 법을 배우는 연습용 저장소입니다.

## 관련 링크

- 강의 본문: https://docs.claude-hunt.com
- 수강생 결과물 공유: https://claude-hunt.com

## 기술 스택

- Next.js 16 (App Router, Turbopack)
- React 19
- Tailwind CSS v4
- shadcn/ui (radix-maia 스타일, taupe 베이스)
- TypeScript / ESLint / Prettier
- 패키지 매니저: bun 1.3.6

## 시작하기

### 1. 준비물

- [Git](https://git-scm.com)
- [bun](https://bun.sh) 1.3 이상 (이 저장소는 bun 1.3.6 기준이며, 1.4.5에서도 확인했습니다)
- Node.js: Next.js 16을 실행하는 데 필요하므로 최신 LTS를 설치해 두세요 (v26.14.0에서 확인)

설치 여부는 아래 명령으로 확인합니다.

```bash
bun -v
node -v
```

### 2. 저장소 받기

```bash
git clone <저장소 주소>
cd todo-tutorial1
```

### 3. 의존성 설치

```bash
bun install
```

`bun.lock`에 적힌 버전 그대로 설치하려면 `bun install --frozen-lockfile`을 쓰세요.

### 4. 개발 서버 실행

```bash
bun dev
```

`Ready`라고 나오면 브라우저에서 [http://localhost:3000](http://localhost:3000) 을 엽니다. 종료는 터미널에서 `Ctrl + C`입니다.

다른 프로그램이 3000번 포트를 쓰고 있다면 포트를 바꿔 띄웁니다.

```bash
bun dev -p 3100
```

같은 프로젝트의 개발 서버는 한 번에 하나만 실행됩니다. `Another next dev server is already running`이 나오면 이미 떠 있는 서버를 `Ctrl + C`로 끈 뒤 다시 실행하세요.

### 5. 잘 설치됐는지 확인

```bash
bun run lint       # ESLint
bun run typecheck  # tsc --noEmit
bun run test       # Vitest (테스트 4개 파일, 16개)
```

세 명령이 모두 오류 없이 끝나면 준비 완료입니다.

### 자주 쓰는 스크립트

```bash
bun run build      # 프로덕션 빌드
bun run start      # 빌드 결과 실행 (먼저 build 필요)
bun run lint       # ESLint
bun run typecheck  # tsc --noEmit
bun run test       # 테스트 한 번 실행
bun run test:watch # 테스트 감시 모드
bun run format     # Prettier 포맷팅
```

`bun run start`는 `bun run build`를 먼저 해야 동작합니다. 다른 포트는 `bun run start -- -p 3100`처럼 지정합니다.

## 레슨별 시작 브랜치

레슨마다 시작 시점의 코드를 `lesson/<레슨 이름>` 브랜치로 제공합니다. 레슨 본문이 안내하는 브랜치로 바꾼 뒤 따라가세요.

```shell
git checkout lesson/claude-md
```

## 컴포넌트 추가

shadcn/ui 컴포넌트는 다음과 같이 추가합니다.

```bash
bunx --bun shadcn@latest add button
```

`components/ui` 디렉토리에 컴포넌트가 추가됩니다.

## 컴포넌트 사용

```tsx
import { Button } from "@/components/ui/button";
```
