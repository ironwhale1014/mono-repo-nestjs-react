# NestJS + React 모노레포

pnpm 워크스페이스를 사용해 NestJS와 React를 하나의 저장소에서 관리하는 프로젝트입니다. 각 앱은 자체 `package.json`으로 의존성과 스크립트를 관리합니다.

## 프로젝트 구조

```text
.
├── nestjs/                 # NestJS 백엔드
├── react/                  # React 프론트엔드
├── docs/                   # 프로젝트 작업 규칙
├── package.json            # 공통 실행 및 빌드 스크립트
├── pnpm-workspace.yaml     # 워크스페이스 설정
└── pnpm-lock.yaml          # pnpm 의존성 잠금 파일
```

## 시작하기

Node.js와 pnpm이 설치되어 있어야 합니다. 이 프로젝트의 pnpm 버전은 루트 `package.json`에 지정되어 있습니다.

저장소를 내려받은 뒤 루트에서 의존성을 설치합니다.

```bash
pnpm install
```

NestJS와 React를 함께 실행합니다.

```bash
pnpm dev
```

각 앱을 따로 실행할 수도 있습니다.

```bash
pnpm dev:nest
pnpm dev:react
```

두 앱을 빌드하려면 다음 명령을 실행합니다.

```bash
pnpm build
```

## 이 저장소를 템플릿으로 사용하기

`degit`을 사용하면 이 저장소의 파일을 가져와 새로운 프로젝트를 만들 수 있습니다.

### 최신 `main` 기준

```bash
pnpm dlx degit 'ironwhale1014/mono-repo-nestjs-react#main' my-app && pnpm --dir my-app install
```

### 특정 커밋 기준

```bash
pnpm dlx degit 'ironwhale1014/mono-repo-nestjs-react#9bba58e' my-app && pnpm --dir my-app install
```

`my-app`은 원하는 폴더명으로, `9bba58e`는 원하는 커밋 해시로 변경할 수 있습니다. 태그가 있다면 커밋 해시 대신 `#v1.0.0`처럼 지정할 수도 있습니다.

생성한 프로젝트는 다음 명령으로 실행합니다.

```bash
cd my-app
pnpm dev
```

`degit`은 기존 Git 이력을 가져오지 않습니다. 새 저장소로 관리하려면 프로젝트 폴더에서 `git init`을 실행하세요.

## 작업 규칙

- [커밋 규칙](docs/commit_rules.md)
- [이슈 작성 규칙](docs/issue_rules.md)
- [Pull Request 규칙](docs/pull_request_rules.md)

## 템플릿 목록

| 템플릿 | 커밋 해시 |
| --- | --- |
| NestJS + React 기본 모노레포 | `9bba58e` |
