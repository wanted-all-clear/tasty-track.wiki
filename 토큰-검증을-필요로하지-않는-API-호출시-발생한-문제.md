## ✔️ 상황 요약

애플리케이션의 로그인 및 회원가입 API 호출 시, 토큰 검증을 처리하는 필터에서 `NullPointerException`이 발생했습니다. 이 문제는 특정 엔드포인트에 대해 인증이 필요 없지만, 모든 요청이 필터를 통과하면서 발생한 오류입니다.

<br>

## 🔥 문제 발생

로그인 및 회원가입 API 호출 시, `NullPointerException`이 발생했습니다. 문제는 토큰 검증을 수행하는 필터가 토큰이 `null`인 경우에도 검증을 시도하기 때문에 발생했습니다.

![image](https://github.com/user-attachments/assets/cabcbce6-a9df-42e8-afeb-108c28ceac42)

<br>

## 🧐 원인 분석

1. **필터에서의 토큰 검증**: 필터는 모든 요청에 대해 토큰 검증을 수행하도록 설정되어 있습니다. 하지만 로그인 및 회원가입 API 호출 시, 이들 요청은 인증이 필요 없도록 설정되어 있어야 했습니다.
2. **토큰 검증 로직**: 필터에서 토큰이 `null`일 때도 `getAuthentication` 메서드를 호출하면서 `NullPointerException`이 발생했습니다. 이 메서드는 `null` 토큰에 대해 적절히 처리하지 못하고 예외를 던졌습니다.
3. **WebSecurityConfig 설정**: WebSecurityConfig의 설정에서 `/api/users/**`, `/h2-console/**`, `/swagger-ui/**`에 대한 요청은 인증이 필요 없도록 설정되었지만, 필터는 모든 요청에 대해 토큰 검증을 시도하고 있었습니다.

<br>

## 🧯 해결 방법

1. **토큰 검증 로직 수정**: 필터에서 토큰이 `null`인 경우에는 인증을 설정하지 않도록 로직을 수정했습니다. 이제 필터는 토큰이 존재하는 경우에만 검증을 수행합니다.
    
    수정된 필터 코드:
    
    ```java
    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
        // header에서 token을 받아온다
        String token = tokenProvider.resolveToken(request);
    
        if (token != null) {
            Authentication authentication = tokenProvider.getAuthentication(token, response);
            SecurityContextHolder.getContext().setAuthentication(authentication);
        }
        filterChain.doFilter(request, response);
    }
    ```
    
2. **WebSecurityConfig 설정 검토**: WebSecurityConfig에서 인증이 필요 없는 엔드포인트를 올바르게 설정하여, 필터에서 인증이 필요한 요청만 검증하도록 합니다. 이미 설정이 올바르게 되어 있었으므로, 필터의 조건부 검증만 수정하면 됩니다.