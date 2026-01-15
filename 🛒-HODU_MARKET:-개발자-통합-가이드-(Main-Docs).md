# 🛒 HODU_MARKET: 개발 가이드 및 시스템 명세 (Main)

HODU_MARKET은 프레임워크 없이 순수한 Vanilla JavaScript와 Web Components 표준 기술을 기반으로 구축된 프로젝트입니다. 본 문서는 시스템 아키텍처와 컴포넌트 활용법을 정의합니다.

# 📚 목차 (Table of Contents)
1. [**프로젝트 시작하기**](#1-프로젝트-시작하기)
2. [**핵심 아키텍처 Deep Dive**](#2-핵심-아키텍처-deep-dive)
3. [**코드 구조 및 패턴**](#3-코드-구조-및-패턴)
4. [**컴포넌트 라이브러리 (API Reference)**](#4-컴포넌트-라이브러리-api-reference)
5. [**개발 및 협업 규칙**](#5-개발-및-협업-규칙)

---

# 1. 프로젝트 시작하기 (Getting Started)

### 🛠 기술 스택 (Tech Stack)
* **Core**: Vanilla JS (ES6+), Web Components (Custom Elements)
* **Build Tool**: Vite (Fast HMR & Optimized Build)
* **Style**: Component-scoped CSS (loadStyles를 통한 동적 로딩)
* **Quality**: ESLint, Prettier

### 🚀 실행 방법
```bash
npm install      # 의존성 설치
npm run dev      # 개발 서버 실행
npm run build    # 프로덕션 빌드
```
## 2. 핵심 아키텍처 (Core Architecture)
🧩 자동 컴포넌트 로딩 (vite-plugin-auto-components)
HTML 태그만 작성하면 별도의 import 없이 컴포넌트가 자동으로 로드되는 시스템입니다.

### ⚙️ 작동 원리

HTML 파싱: 빌드 시 HTML 내의 <folder-file> 형태 태그를 감지합니다.

경로 매핑: 태그명을 분석하여 src/component/[folder]/[file].js 경로를 찾습니다.

자동 주입: 해당 파일의 import 구문을 생성하여 HTML에 주입합니다.

### 🚨 명명 규칙 (Naming Convention)

태그 형식: <폴더명-파일명> (예: <etc-checkbox>)

파일 위치: src/component/[폴더명]/[파일명].js

제약 사항: 폴더명에는 하이픈(-)을 절대 사용할 수 없습니다.
```
[자동 매핑 성공/실패 예시]
- <etc-checkbox>       => etc/checkbox.js (✅ 성공)
- <button-large>       => button/large.js (✅ 성공)
- <user-profile-card>  => user/profile-card.js (✅ 성공: 파일명 하이픈 OK)
- <checkbox>           => (폴더명 누락으로 로드 불가) (❌ 실패)
- <user-profile-card>  => user-profile/card.js (❌ 실패: 폴더명 하이픈 불가)
```

## 3. 코드 구조 및 패턴 (Patterns)

🏗️ 컴포넌트 내부 구조 (Component Template)
모든 웹 컴포넌트는 HTMLElement를 상속받으며, 일관된 생명주기 패턴을 따릅니다.
```
class MyComponent extends HTMLElement {
  connectedCallback() {
    this.render();               // HTML 렌더링
    this.loadStyles();           // CSS 동적 로드
    this.attachEventListeners();  // 이벤트 리스너 등록
  }

  render() {
    this.innerHTML = `
      <div class="my-component">
        <button>Click Me</button>
      </div>
    `;
  }

  loadStyles() {
    if (!document.querySelector('link[href*="my-style.css"]')) {
      const link = document.createElement('link');
      link.rel = 'stylesheet';
      link.href = '/src/component/folder/my-style.css';
      document.head.appendChild(link);
    }
  }

  attachEventListeners() {
    this.querySelector('button').addEventListener('click', () => {
      this.dispatchEvent(new CustomEvent('my-event', { bubbles: true }));
    });
  }
}
customElements.define('folder-file', MyComponent);
```
### 디렉토리 구조 (Project Structure)
```
src/
├── component/      # ✅ 웹 컴포넌트 관리 (핵심 영역)
│   ├── etc/        # 공통 UI (checkbox, amount-count 등)
│   ├── button/     # 버튼 관련 (large, tab 등)
│   └── input/      # 입력 폼 관련 (id, password 등)
├── pages/          # 페이지별 진입점 (MPA 구조)
├── assets/         # 정적 리소스 (이미지, 전역 CSS)
└── js/             # 공통 유틸리티 (utils.js 등)
```

## 4. 컴포넌트 라이브러리 (API Reference)
🔵 Button (버튼)
<button-large> : 범용 대형 버튼 (width 속성으로 너비 조절)

<button-tab> : 탭 메뉴용 (setActive(bool) 메서드로 활성화 제어)

🟡 Input (입력 필드)
<input-idcheck> : 실시간 아이디 유효성 검사 (4자 미만 시 에러)

<input-itemname> : 상품명 입력 (0/50 글자 수 카운터 포함)

<input-price> : 숫자 전용 입력 및 3자리 단위 콤마 자동 적용

<input-password> : 비밀번호 전용 입력 폼

🟢 ETC (기타 공용)
<etc-amount-counter> : 수량 조절 UI (min, max 범위 제한)

<etc-checkbox> : 커스텀 체크박스 (클릭 시 라벨 상태 연동)

<etc-num-dropdown> : 전화번호 앞자리 선택 (커스텀 스크롤바)

## 5. 개발 및 협업 규칙 (Rules)
🚩 Git 커밋 메시지 컨벤션
feat : 새로운 기능 추가

style : CSS 변경 및 UI 디자인 수정

fixed : 버그 수정 및 로직 최적화

etc : 문서 수정 및 기타 단순 작업

branch : 팀원별 이름, 이니셜명으로 작업후 gitcheckout 및 git branch-d<삭제 브렌치이름> 작업진행

🎨 코드 관리 및 스타일 규칙
Encapsulation: 모든 컴포넌트는 loadStyles()를 호출하여 스타일을 독립적으로 관리합니다.

Refactoring: 현재 한 파일에 여러 컴포넌트가 묶인 경우(예: input/id.js), 향후 파일당 1개 클래스 분리를 원칙으로 합니다.
