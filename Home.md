# ChatForYou.io - 화상 채팅 서비스

Welcome to the front-chatforyou-io wiki!

## 프로젝트 개요

ChatForYou.io는 실시간 화상 채팅 서비스를 제공하는 웹 애플리케이션입니다. 이 서비스는 Next.js, React, OpenVidu를 기반으로 구축되었으며, 사용자들이 쉽게 화상 채팅방을 만들고 참여할 수 있는 기능을 제공합니다.

## 주요 기능

1. 인증 기능 (auth.ts)

- 이메일/비밀번호 로그인
- 소셜 로그인 (provider 방식)
- 이메일 유효성 검사
- 액세스/리프레시 토큰 관리
- 로그아웃, 토큰 갱신 기능

2. 사용자 기능 (user.ts)

- 회원가입
- 정보 수정/삭제
- 닉네임 중복 체크
- 사용자 리스트 및 현재 접속자 조회

3. 채팅방 기능 (chatroom.ts)

- 채팅방 생성
- 목록 조회, 상세 정보
- OpenVidu 토큰 발급 및 세션 참여

## 기술 스택

- **Frontend**: Next.js 14 기반 CSR/SSR 병행 구조
- **UI 라이브러리 및 스타일링**: Tailwind CSS, clsx
- **인증**: Firebase Authentication (소셜 및 이메일/비밀번호 로그인 지원)
- **API 통신**: Axios 기반 RESTful 통신 구조
- **폼 및 유효성 검사**: React Hook Form + Zod
- **화상 통화**: OpenVidu WebRTC 세션 기반 구조
- **상태 관리**: React Context API (OpenViduContext, SessionContext 등)
- **테스트**: Jest, React Testing Library (유닛 및 컴포넌트 테스트 중심)