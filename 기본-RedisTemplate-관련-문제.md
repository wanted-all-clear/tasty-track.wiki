## ✔️ 상황 요약

사용자가 조회한 포스트의 리뷰들을 Redis에 캐싱해 두고, 이후 포스트 조회 API가 호출되었을 때 `Redis`에서 해당 데이터를 조회하려고 했습니다. 그러나 `RedisTemplate`이 생성되지 않는 문제가 발생했습니다.

<br>

## 🔥 문제 발생

`Spring Boo`t는 `yml` 파일에 `redis` 설정을 등록하면 기본적으로 `RedisTemplate`을 생성합니다. 따라서 별도로 `RedisTemplate`을 생성하지 않고 테스트 코드를 실행했으나, `RedisTemplate`이 존재하지 않아 오류가 발생했습니다.

<br>

## 🧐 원인 분석
문제는 `Redis`에 저장하려던 값의 타입이 `List<ReviewResponse>`였기 때문입니다. `Spring Boot`에서 기본적으로 생성하는 `Key`와 `Value`가 `String`인 데이터를 저장하므로, 제가 저장하려던 데이터 타입에 맞는 `RedisTemplate`이 존재하지 않았던 것입니다.

<br>

<br>

## 🧯 해결 방법

`RedisConfig`를 생성해서 `RedisTemplate<String, Object>`를 직접 생성해주었습니다.
