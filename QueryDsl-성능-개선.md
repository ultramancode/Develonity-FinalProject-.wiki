### 기존 JPA Repository 메소드 활용한 조회 방식 

![기존26ms](https://user-images.githubusercontent.com/116135174/231164934-92969a0c-4845-4391-9160-d10e3f221706.png)


### QueryDsl 활용한 조회 방식
![이후10ms](https://user-images.githubusercontent.com/116135174/231164981-78cb09ed-e1c1-4d9d-b78b-29fd83c458e4.png)


(26 - 10) / 10 = 1.6

160% 성능 개선