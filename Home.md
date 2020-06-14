## Spring Boot의 actuator로 URL Mapping 정보 보는 법
~~~
http://localhost:9090/actuator/mappings
~~~
# Create/Add
## **1. POST http://localhost:9090/api/v1/products**
 : 새로운 Product 추가

* ### **Postman 실행결과**

![Postman_1](https://user-images.githubusercontent.com/55798246/84602471-aeeede80-aec2-11ea-8387-c5ae504cc660.JPG)


* ### **/actuator/mappings 에서의 URL Mapping 정보**

![actuator_1](https://user-images.githubusercontent.com/55798246/84602435-69caac80-aec2-11ea-9c5f-460290317548.JPG)

***

# RETRIEVE/GET
## **2. GET http://localhost:9090/api/v1/products**
 : 전체 Product 리스트 보기
* ### **Postman 실행결과**

![Postman_2](https://user-images.githubusercontent.com/55798246/84602467-aa2a2a80-aec2-11ea-99c8-c46706d640aa.JPG)

* ### **/actuator/mappings 에서의 URL Mapping 정보**

![actuator_2](https://user-images.githubusercontent.com/55798246/84602455-9a124b00-aec2-11ea-842d-e0d26807d20f.JPG)

## **3. GET http://localhost:9090/api/v1/products/{id}**
 : 해당 id의 Product 보기
* ### **Postman 실행결과**

![Postman_3_1](https://user-images.githubusercontent.com/55798246/84602469-ae564800-aec2-11ea-9b89-fdf3c0a08250.JPG)
![Postman_3_2](https://user-images.githubusercontent.com/55798246/84602478-b6ae8300-aec2-11ea-9743-7976566fce9f.JPG)

* ### **/actuator/mappings 에서의 URL Mapping 정보**

![actuator_3](https://user-images.githubusercontent.com/55798246/84602457-9d0d3b80-aec2-11ea-8fed-ee65ec832ca8.JPG)

## **4. GET http://localhost:9090/api/v1/products/category/{category}**
 : 해당 category인 Product 리스트 보기
* ### **Postman 실행결과**

![Postman_4](https://user-images.githubusercontent.com/55798246/84602485-bd3cfa80-aec2-11ea-9a7f-8f5278843ca7.JPG)
![Postman_4_2](https://user-images.githubusercontent.com/55798246/84602490-c037eb00-aec2-11ea-8548-3647b194d8e0.JPG)

* ### **/actuator/mappings 에서의 URL Mapping 정보**

![actuator_4](https://user-images.githubusercontent.com/55798246/84602460-9f6f9580-aec2-11ea-8238-582227fea03c.JPG)

***
# UPDATE
## **5. PUT http://localhost:9090/api/v1/products/{id}**
 : 해당 id의 Product 수정
* ### **Postman 실행결과**

![Postman_5](https://user-images.githubusercontent.com/55798246/84602492-c29a4500-aec2-11ea-9f87-83c30f4d7b83.JPG)

* ### **/actuator/mappings 에서의 URL Mapping 정보**

![actuator_5](https://user-images.githubusercontent.com/55798246/84602462-a1d1ef80-aec2-11ea-9ce2-4d7273c8fe6b.JPG)

***
# DELETE
## **6. DELETE http://localhost:9090/api/v1/products/{id}**
 : 해당 id의 Product 삭제
* ### **Postman 실행결과**

![Postman_6](https://user-images.githubusercontent.com/55798246/84602496-c62dcc00-aec2-11ea-8906-56b19ffcb1c3.JPG)

* ### **/actuator/mappings 에서의 URL Mapping 정보**

![actuator_6](https://user-images.githubusercontent.com/55798246/84602465-a4344980-aec2-11ea-9aae-6a64e14c199d.JPG)