### Refresh**Token 사용(JWT)**

문제점

- access token만 사용하면 사용자가 잦은 로그아웃을 경험하게 되고 보안적으로도 취약

해결책

- refresh token을 도입하여 access token의 유효기간을 짧게 가져감
        
![refresh1](https://user-images.githubusercontent.com/116135174/231174322-73ccec4b-4f41-407b-ad0b-d0d2492cbb93.png)


- RTR(refresh token rotation)을 도입하여 refresh token이 탈취된 경우의 문제점도 보완
    
![refresh2](https://user-images.githubusercontent.com/116135174/231174354-2d07e863-4998-4fc2-a850-e946d72cdbeb.png)

