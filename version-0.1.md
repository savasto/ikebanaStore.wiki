Version 0.0.1
[version 0.0.1](https://github.com/savasto/ikebanaStore/tree/59f7542291248da669cb2142fdc92d971c4f7ba6)

**Project Structure v 0.0.1**


![project0 01structure](https://github.com/savasto/ikebanaStore/assets/95971050/f987315d-06da-4038-bc6f-d518570dd52c)


**Model**


![ProductClass](https://github.com/savasto/ikebanaStore/assets/95971050/3ffd0f09-c9a4-4e53-8ffa-dc51ca3d5835)

![BouquetClass](https://github.com/savasto/ikebanaStore/assets/95971050/e38d7be5-6516-4ecf-b98f-def1c9a63a2b)

![BouquetOrder](https://github.com/savasto/ikebanaStore/assets/95971050/3db573d0-6421-4924-bcb0-9ffbceaccf90)


**Controller**


![BouquetController](https://github.com/savasto/ikebanaStore/assets/95971050/779c07e8-5bcd-44b1-a850-109ce49bc207)

![OrderController](https://github.com/savasto/ikebanaStore/assets/95971050/6aa36a1b-17e2-438e-8804-cc51c3841d06)


**Web Controller**


![WebController](https://github.com/savasto/ikebanaStore/assets/95971050/702e6246-51c5-4e22-81ea-56b7abc0b4b7)


**Thymeleaf templates**

**Home**

![home html Template](https://github.com/savasto/ikebanaStore/assets/95971050/7853ffd9-f21c-497f-8dc9-de9f875ba6ec)
![localhost8080](https://github.com/savasto/ikebanaStore/assets/95971050/d4c6c25a-f38b-43d2-8475-0da9b74d3f73)

**Design**

![design html template](https://github.com/savasto/ikebanaStore/assets/95971050/1dc99bb6-d31b-49ca-931e-a86f68b5a701)

![localhost8080 design](https://github.com/savasto/ikebanaStore/assets/95971050/5525fa49-f8e8-45bb-aaa4-1d91d0728729)

**Order Form**


![orderForm html template](https://github.com/savasto/ikebanaStore/assets/95971050/ce76dda7-7932-45c3-b3cb-4c5e9bade95d)

![localhost8080 orders current](https://github.com/savasto/ikebanaStore/assets/95971050/ffdf8384-50c1-4d43-a190-8c8bb3cf783d)


**Converter**

A converter is any class that implements Spring’s Converter convert() interface and implements its method to take one value and convert it to
another. To convert a String to an Product weĺl use the ProductByIdConverter is annotated with to make it IngredientByIdConverter @Component
discoverable as a bean in the Spring application context. Spring Boot autoconfiguration willdiscover this, and any other beans, and will automatically register them with Spring Converter MVC to be used when conversion of request parameters to bound properties is needed.
![ProductByIdConverter](https://github.com/savasto/ikebanaStore/assets/95971050/6817d81f-204e-4977-b59d-0749c444f142)










