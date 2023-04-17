<br>

### Redis를 활용한 Cache기능으로 전체 유저 조회 기능 성능 개선(성능 개선율 : 200%) ###

---

<br>

![redisCache](https://user-images.githubusercontent.com/116135174/232497433-f78e73e0-1436-4ca9-921e-04ae872f9cb0.png)

### Redis Cache 사용

- 사용자가 늘어남에 따라 DB에 부하가 가해지기 시작한다.
- 이 부하를 줄이기 위해 한 번 읽어온 데이터를 저장하고 
다시 요청하는 경우 빠르게 결과 값을 받을 수 있도록 함 (캐싱)
- 가장 먼저 캐시에 데이터가 있는지 확인 → 데이터가 있으면 캐시 데이터 사용
- 데이터가 없으면 실제 DB데이터 사용 → DB데이터를 캐시에 저장

---

### **실행 시간 차이**

<aside>
💡 

**성능개선율 : 200%**

 : **(32 - 16) / 16 = 2**

* 개선 전 : 32ms

* 개선 후 : 16ms

</aside>

---
### 기존 조회 방식

![캐시전32ms](https://user-images.githubusercontent.com/116135174/232497569-6858bd78-1eb3-44b2-8872-44476b0b3e7f.png)

* 실행시간 : 32ms

### Cache 적용 후 조회 방식

![캐시후16ms](https://user-images.githubusercontent.com/116135174/232497588-321e5dd5-a03b-42ac-8a01-6fc7cfc3efe7.png)

* 실행시간 : 16ms