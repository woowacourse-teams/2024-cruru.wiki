# AWS에서 프론트엔드 리소스 빌드 및 배포 환경 구축

# CI
## 프론트엔드 CI 구현 다이어그램
![FE CI 구현 다이어그램](https://github.com/user-attachments/assets/1453e0cc-819d-48bb-a186-d4f68a671854)

## PR Open 및 리뷰 요청시 테스트 실행 및 검증 구현 코드

```YAML
name: FE/CI - 테스트 실행 및 검증

on:
  pull_request:
    types: [opened, ready_for_review]
    branches:
      - fe/develop

jobs:
  run-test-pr-opened:
    if: startsWith(github.head_ref, 'fe-')
    runs-on: ubuntu-22.04
    permissions:
      pull-requests: write
    defaults:
      run:
        working-directory: ./frontend

    steps:
      - name: 저장소 checkout
        uses: actions/checkout@v4

      - name: Node.js 셋업
        uses: actions/setup-node@v4
        with:
          node-version: 20.x

      - uses: actions/cache@v4
        id: npm-cache
        with:
          path: |
            frontend/node_modules
            ~/.npm
          key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}

      - name: 애플리케이션 의존성 항목들 설치
        if: steps.npm-cache.outputs.cache-hit != 'true'
        run: npm ci

      - name: 백엔드 API 연동용 환경변수 설정
        run: |
          echo "REACT_APP_CRURU_API_URL=${{ secrets.API_URL }}" >> .env.production

      - name: 애플리케이션 기능 테스트
        run: npm run test -- --passWithNoTests
```

## `fe/develop` merge시 테스트 실행 및 빌드 구현 코드

```YAML
name: FE/CI - 기능 테스트, 빌드 및 Chromatic 배포

on:
  push:
    branches:
      - fe/develop

jobs:
  build:
    runs-on: ubuntu-22.04
    defaults:
      run:
        working-directory: ./frontend
    concurrency:
      group: ${{ github.workflow }}
      cancel-in-progress: true

    steps:
      - name: 저장소 checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Node.js 셋업
        uses: actions/setup-node@v4
        with:
          node-version: 20.x

      - uses: actions/cache@v4
        id: npm-cache
        with:
          path: |
            frontend/node_modules
            ~/.npm
          key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}

      - name: 애플리케이션 의존성 항목들 설치
        if: steps.npm-cache.outputs.cache-hit != 'true'
        run: npm ci

      - name: 백엔드 API 연동용 환경변수 설정
        run: |
          echo "REACT_APP_CRURU_API_URL=${{ secrets.API_URL }}" >> .env.production

      - name: 애플리케이션 기능 테스트
        run: npm run test -- --passWithNoTests

      - name: 애플리케이션 빌드
        run: npm run build

      - name: 컴포넌트 Storybook을 Chromatic으로 배포
        uses: chromaui/action@latest
        with:
          projectToken: ${{ secrets.CHROMATIC_PROJECT_TOKEN }}
          workingDir: frontend

      - name: 빌드된 파일을 artifact로 업로드
        uses: actions/upload-artifact@v4
        with:
          name: fe-dev-dist
          path: frontend/dist
```

# CD
## 프론트엔드 CD 구현 다이어그램

![FE CD 구현 다이어그램](https://github.com/user-attachments/assets/90896e6e-3178-4a4a-b4ab-d08c7e01793e)
