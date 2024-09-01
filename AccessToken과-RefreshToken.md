## 🧐 상황
API 요청 시, 사용자의 인증이 필요했습니다. 즉, 사용자가 우리 서비스의 회원인지 확인할 방법이 필요했습니다.

<br>

## 🛠️ 선택 기술
AccessToken: JWT (JSON Web Token)

<br>

RefreshToken: Spring의 SecureRandom을 활용해 랜덤한 난수로 생성

<br>

## 🙋 선택 이유
1. JWT (JSON Web Token) 선택

* 간편한 인증: JWT는 사용자 정보를 토큰 안에 담아 인증합니다. API 호출 시 서버는 이 토큰을 확인하여 사용자를 인증합니다.
* 서버 부담 감소: JWT는 세션을 유지할 필요가 없어 서버 부담이 줄어들고, 확장성이 좋아집니다.
* 보안성: JWT는 서명되어 있어 데이터 변조를 방지하며, 민감한 정보를 안전하게 전달할 수 있습니다.

<br>

2. RefreshToken 사용 결정

* Access Token 만료 문제 해결: Access Token은 짧은 유효 기간을 가지며, 만료 시 사용자에게 재로그인을 요구합니다. RefreshToken을 사용하면 Access Token이 만료되더라도 사용자가 새로운 Access Token을 발급받을 수 있습니다.
* 보안 강화: RefreshToken은 긴 유효 기간을 가지며, 서버 측에서만 검증됩니다. 이로 인해 Access Token이 탈취되더라도 RefreshToken을 통해 새로운 Access Token을 발급받는 것이 어려워져 보안이 강화됩니다.
* 사용자 편의성: 사용자가 로그인 상태를 유지할 수 있도록 도와줍니다. Access Token이 만료되더라도 RefreshToken을 사용하여 자동으로 새로운 Access Token을 발급받아, 로그인 과정을 반복하지 않아도 됩니다.