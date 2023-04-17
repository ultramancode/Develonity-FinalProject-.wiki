<br>

### Redis를 활용하여 Refresh**Token 저장, RTR(RefreshTokenRotation) 방식 사용 및 로그아웃 시 AccessToken을 BlackList로 저장**

---


### **기존 JWT(JSON Web Token)의 문제점**

- 한번 만들어진 토큰을 제어할 수 없고, 이를 위해 만료 시간을 짧게 하면 잦은 로그인이 필요해짐
- 토큰을 지울 수 없으므 로그아웃에 문제가 있다.

### **보완책**

- **Refresh Token 기능 추가**
    - Refresh Token을 도입하여 Access Token의 만료 시간을 짧게 해도 잦은 로그인 문제가 발생하지 않도록 함 (AccessToken 30분, RefreshToken 2주일로 설정)
    
![1](https://user-images.githubusercontent.com/116135174/232501172-24995d65-c508-4f93-a056-0c16d59d528e.png)

    

- **Refresh Token이 탈취당할 경우를 대비한 RTR(Refresh Token Rotation) 기능 추가**
    - 로그인과 리이슈 할 때마다 유효한 Refresh Token 생성, Redis에 저장 및 비교 과정 거침

![2](https://user-images.githubusercontent.com/116135174/232501190-bdfdc723-37fd-4bcd-b8b8-133e53c77c56.png)


- **Access Token을 Black List로 저장하면서 로그아웃 기능 구현**
    - 로그아웃 시, Redis에서 RefreshToken을 삭제하고, AccessToken을 Black List로 저장하여 Filter 단계에서 거름

![3](https://user-images.githubusercontent.com/116135174/232501219-a604029f-fb76-483e-88df-589924011fcc.png)


![4](https://user-images.githubusercontent.com/116135174/232501293-44790174-a0a3-4f58-b416-25a280cb391a.png)


