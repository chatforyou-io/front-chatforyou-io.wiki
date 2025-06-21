## 설치 및 실행

1. 저장소 클론:
   ```
   git clone https://github.com/chatforyou-io/front-chatforyou-io
   ```

2. 의존성 설치:
   ```
   npm install
   ```

3. 개발 서버 실행:
   ```
   npm run dev
   ```

4. 프로덕션 빌드:
   ```
   npm run build
   ```

5. 프로덕션 서버 실행:
   ```
   npm run start:prod
   ```

## 환경 설정

프로젝트 실행을 위해 다음 환경 변수를 설정해야 합니다:

- **NEXT_PUBLIC_DOMAIN**: 프론트엔드 앱의 도메인 주소
- **NEXT_PUBLIC_API_DOMAIN**: 백엔드 API 서버의 도메인 주소
- **JWT_SECRET**: JWT 토큰 서명 및 검증을 위한 비밀 키
- **KAKAO_CLIENT_SECRET**: 카카오 보안 강화를 위한 Secret 키 
- **KAKAO_CLIENT_ID**: 카카오 개발자 콘솔에서 발급받은 REST API 키
- **KAKAO_REDIRECT_URI**: 카카오 로그인 성공 후 리디렉션될 URI
- **KAKAO_STATE**: CSRF 방지를 위한 임의 문자열
- **NAVER_CLIENT_SECRET**: 네이버 보안 강화를 위한 Secret 키 
- **NAVER_CLIENT_ID**: 네이버 개발자 콘솔에서 발급받은 REST API 키
- **NAVER_REDIRECT_URI**: 네이버 로그인 성공 후 리디렉션될 URI
- **NAVER_STATE**: CSRF 방지를 위한 임의 문자열
- **GOOGLE_CLIENT_SECRET**: 구글 보안 강화를 위한 Secret 키 
- **GOOGLE_CLIENT_ID**: 구글 개발자 콘솔에서 발급받은 REST API 키
- **GOOGLE_REDIRECT_URI**: 구글 로그인 성공 후 리디렉션될 URI
- **GOOGLE_STATE**: CSRF 방지를 위한 임의 문자열