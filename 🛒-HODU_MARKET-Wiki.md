# 🛒 HODU_MARKET Wiki

**HODU_MARKET**은 Vanilla JavaScript와 Web Components를 기반으로 구축된 쇼핑몰 프로젝트입니다. 프레임워크 의존성을 최소화하고 브라우저 표준 기술을 활용하여 가볍고 빠른 성능을 구현합니다.

---

## 1. 프로젝트 개요 (Overview)

### 🛠 기술 스택 (Tech Stack)
- **Core**: Vanilla JS (ES6+), Web Components
- **Build Tool**: [Vite](https://vitejs.dev/)
- **Style**: CSS (Component-scoped dynamic loading)
- **Linting**: ESLint, Prettier

### 🚀 빠른 시작 (Quick Start)
```bash
# 의존성 설치
npm install

# 개발 서버 실행
npm run dev

# 프로덕션 빌드
npm run build


#📂 프로젝트 구조 (Project Structure)
src/
├── component/        # 재사용 가능한 웹 컴포넌트
│   ├── etc/          # 공통 컴포넌트 (체크박스, 카운터 등)
│   ├── button/       # 버튼 컴포넌트
│   └── input/        # 입력 필드 컴포넌트
├── pages/            # 페이지별 진입점 (MPA)
├── assets/           # 이미지, 전역 CSS 등 정적 리소스
└── js/               # 공통 유틸리티 모듈