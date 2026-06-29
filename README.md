# 네이버 AI 반응형 스펙 Hub

Figma 디자인을 기준으로 구성한 네이버 AI 탭의 반응형 스펙 Hub입니다.
단일 HTML 파일로 동작하며, 빌드 과정 없이 정적 호스팅으로 바로 배포할 수 있습니다.

## 구성

- `index.html` — 배포 진입 파일 (Hub 본체, 단일 파일)
- 좌측: IA 트리 사이드바 (현재 `2.1 Main`만 활성, 나머지는 TBD)
- 중앙: 선택한 화면을 Mobile / PC 뷰포트로 렌더 (DevTools식 해상도 조절·드래그 리사이즈)
- 우측: 스펙 인스펙터 (States · 콘텐츠 케이스 · 테마 · 스펙 · 디자인 토큰 · 스페이싱)

## 로컬에서 보기

별도 서버 없이 `index.html`을 브라우저로 열면 됩니다. (Pretendard 폰트만 CDN에서 로드)

## GitHub Pages 배포

```bash
# 1) 저장소 초기화
git init
git add .
git commit -m "feat: 네이버 AI 반응형 스펙 Hub 초기 버전"

# 2) 원격 저장소 연결 (URL은 본인 저장소로 교체)
git branch -M main
git remote add origin https://github.com/<USER>/<REPO>.git
git push -u origin main
```

이후 GitHub 저장소에서:

1. **Settings → Pages** 이동
2. **Source**: `Deploy from a branch`
3. **Branch**: `main` / `/ (root)` 선택 후 저장
4. 1~2분 뒤 `https://<USER>.github.io/<REPO>/` 에서 확인

> `index.html`이 루트에 있으므로 별도 빌드·설정이 필요 없습니다.

## 업데이트 방식

화면은 데이터 주도 구조입니다. 각 항목(leaf)에 스펙 객체를 채우면 화면·컴포넌트·토큰이 자동 반영됩니다.
새 화면 추가 시 `index.html` 내 `IA` 트리와 화면 렌더러만 확장하면 됩니다.

## 기준 소스

- 디자인 소스 오브 트루스: Figma (토큰·간격·상태값)
- 토큰: Blue/700 `#5088e5`, Gray scale, Spacing scale(2–28), Apple SD Gothic Neo
