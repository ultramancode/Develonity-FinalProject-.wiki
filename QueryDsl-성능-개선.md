<br>

### QueryDSL을 활용한 검색 및 조회 기능으로 성능 개선(성능 개선율 : 160%)

---
<br>

### **기존 방식(Spring Data JPA 메소드 활용)**

![기존검색방식](https://user-images.githubusercontent.com/116135174/232498456-7b886b43-fd03-4cd9-92ab-4fa9d184d5ae.png)

- `Spring Data Jpa`를 이용해서 여러 조건의 검색 방식을 구현하기 위해서는 위와 비슷한 메소드들을 **여러 개 작성** 해줘야 하며, 그 방식도 제한적이고 쿼리 성능도 비효율적

### 개선 후 **QueryDSL 활용 방식**

![quer3](https://user-images.githubusercontent.com/116135174/232498573-366263df-1044-4daa-9970-461c8a18585c.png)
![수정방식](https://user-images.githubusercontent.com/116135174/232498617-40c31e00-a940-47e8-9ab7-43ef992e9df0.png)

<br>

- QueryDSL을 활용, 동적 쿼리를 작성해서 한 개 메소드로 여러 검색 및 정렬 조건을 구현
    - where()에 BooleanExpression을 사용해서 한 개의 메소드로 여러 검색 조건을 활용
    - OrderSpecifier를 이용하여 동적 쿼리로 여러 정렬 기능을 활용
- Projection을 사용해서 **Entity 전체를 가져오는 것이 아니라 Select 절에서 원하는 컬럼만 조회하도록 지정함**

<br>

**📌 JPQL 이 아닌 QueryDSL을 사용한 이유 :** 

 동적 쿼리 작성이 용이하며,  JPQL은 문법 오류를 컴파일 시점에서 잡아주지 않는다는 치명적 단점이 존재함

---

### **실행 시간 차이**

<aside>
💡 

**성능개선율 : 160%**

 : **(26 - 10) / 10 = 1.6**

* 개선 전 : 26ms
* 개선 후 : 10ms

</aside>

---

### 기존 JPA Repository 메소드 활용한 조회 방식

![image](https://user-images.githubusercontent.com/116135174/232498740-eb9d7851-c700-4508-aa90-2db0e1fc5ea2.png)

**실행 시간 : 26ms**


### QueryDsl 활용한 조회 방식

![imagef](https://user-images.githubusercontent.com/116135174/232498773-802817c6-0ed4-457a-91fe-e3bae7b9aa15.png)


**실행 시간 : 10ms**