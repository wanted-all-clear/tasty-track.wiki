## ✔️ 상황 요약
Mockito를 이용해 음식점의 상세정보 조회 기능을 테스트 하던 도중 `Invalid use of argument matchers!`이 발생했습니다. repository로 전달되는 파라미터가 총 2개인데 그 중 1개는 service 메소드에서 값을 직접 넣었기 때문에 발생한 오류입니다.


<br>

## 🔥 문제 발생
```
org.mockito.exceptions.misusing.InvalidUseOfMatchersException:
Invalid use of argument matchers!
2 matchers expected, 1 recorded
```
삭제된 음식점을 필터링할 필요가 있었고 그것을 판별할 데이터는 굳이 요청받지 않아도 된다고 판단했기에 service 메소드에 직접적으로 0(false)을 명시함으로써 repository에 전달했습니다. 코드를 수정 후 다시 단위 테스트를 실행해보니 이러한 오류가 발생했습니다. 에러 메세지를 보니까 2개의 matchers가 필요한데 1개만 넘어왔다는 뜻이었습니다.


<br>

## 🧐 원인 분석

```
given(restaurantRepository.findRestaurantByIdAndDeletedYn(anyInt(), false).willReturn(restaurant);
```
matchers는 mockito에서 사용되는 유연한 값으로 any(), anyInt(), anyBoolean() 등등이 존재합니다. 오류가 발생한 코드를 살펴보면 matchers와 실제 값을 혼용해서 사용했기 때문에 발생한 문제로 생각되었습니다.

```
given(restaurantRepository.findRestaurantByIdAndDeletedYn(anyInt(), eq(false)).willReturn(restaurant);
```
위와 같이 수정 후 다시 테스트를 실행해보았지만 똑같은 오류가 발생했습니다. 아무래도 service에서 직접적으로 값을 명시해 주었기 때문에 이러한 오류가 발생하는 것 같았습니다.


<br>

## 🧯 해결 방법
```
public Restaurant getRestaurant(int id, int deletedYn) {

        log.info("상세정보를 요청한 음식점의 id = {}", id);

        Restaurant restaurant = restaurantRepository.findByIdAndDeletedYn(id, deletedYn);
        if (restaurant == null) {
            log.error("조회 가능한 데이터가 존재하지 않습니다.");
            throw new CustomException(ErrorCode.NOT_VALID_PROPERTY);
        }

        if (restaurant.getDeletedYn() == 1) {
            log.error("해당 데이터는 삭제되었습니다.");
            throw new CustomException(ErrorCode.NOT_EXISTENT_RESTAURANT);
        }

        log.info("조회된 음식점의 이름은 {} 입니다.", restaurant.getName());
        return restaurant;
    }
```
service 메소드 파라미터에 deleteYn의 여부를 추가 했더니 테스트가 성공했습니다.