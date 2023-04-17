**기존 방식**

- 동일한 User Entity에서 `Role Enum` 으로 Admin과 User를 구분
- 동일한 security filter와 Authentication Service를 사용

**문제점**

- 근본적으로 User와 Admin의 생명주기가 다름
- User와 Admin의 역할과 그에 따른 기능들이 다름
- User와 Admin의 인증과정을 분리할 수 없음

**해결**

- Entity 및 Package 분리
- security filter와 Authentication Service 분리
- Authentication Service에 `팩토리 패턴` 적용하여 OCP 원칙을 지키고자 노력

![1](https://user-images.githubusercontent.com/116135174/232501701-8d2961d0-e3d6-4ebc-9559-e17e0d913eec.png)

![2](https://user-images.githubusercontent.com/116135174/232501720-491ebef3-de86-4c3f-9d60-e18c53527270.png)
