![](https://user-images.githubusercontent.com/41663269/118829697-4b9ed500-b8f9-11eb-8984-2ccb1e127c88.png)

## 21-05-19 오후 11:17
- 엔티티를 담을 클래스를 다이어그램으로 그렸다
- 아직 컨트롤러나 서비스에 대한 클래스 다이어그램은 다 그리지 못했다
- 비즈니스 로직 설계도 아직이다. 우선 할인정책에 대한 설계를 해보았는데, 이 부분도 보강이 필요할 듯 하다(시퀀스 다이어그램을 그려보자)

## 21-05-21 오후 05:30
### 숙소 컨트롤러와 서비스를 설계함
![](https://user-images.githubusercontent.com/41663269/119107559-4c9b4800-ba5a-11eb-9fc3-0eb4118667b1.png)
- 위와 같이 레파지토리에서 엔티티를 획득하는 서비스와 엔티티를 DTO로 변환하는 서비스를 만들기로 결정함
- 엔티티와 DTO 서로가 서로를 모르는 구조로 만들고 싶어서 RoomDtoConverter 서비스를 만듬
### UserInput 클래스
![](https://user-images.githubusercontent.com/41663269/119107530-460cd080-ba5a-11eb-84bd-014cf531c95f.png)
- 숙소목록조회를 위해서는 위치정보, 숙박일, 인원정보가 필요함
- 이러한 데이터를 담는 DTO클래스인 UserInput클래스를 설계함
- 해당 클래스는 컨트롤러와 RoomService에서 사용한다
