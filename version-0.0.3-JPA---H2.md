version 0.0.3 JPA + H2

**Project Structure **

**Models.** 
It contains the entity POJOs (Plain Old Java Object) that represents a table in a relational database which in our case is H2.

**Controllers.** 
This provides configuration for communication of the API with the outside world. All kinds of request mappings such as GET, PUT, POST, DELETE can be configured in the controllers and are used to make api endpoints for the outside world.

**Repositories.** This are usually interfaces which extend other classes, which provide some basic methods to work with the CRUD operations and other complicated tasks.

**Services.** These are the actual classes which get get called by the controllers and which in turn call the functions of the repositories to interact with the database. Thus services act as a bridge between the database or the repositories and the controllers or the world outside the API.

![ProjectStructure](https://github.com/savasto/ikebanaStore/assets/95971050/3471b0e2-1a11-487c-8103-147d1d5de738)


***


1. **JPA** **Persisting data with Spring Data JPA**

![jpaDependencyPom](https://github.com/savasto/ikebanaStore/assets/95971050/2d2d243a-24ab-4e43-b1ce-ae907e33107d)

2. Annotating the domain as entities

In addition to the JPA-specific annotations, you’ll also note that you’ve added a
@NoArgsConstructor annotation at the class level. JPA requires that entities have a
no-arguments constructor, so Lombok’s does that for you. You don’t @NoArgsConstructor
want to be able to use it, though, so you make it by setting the access attribute to private
AccessLevel.PRIVATE final . And because there are properties that must be set, you also set
the attribute to , which results in the Lombok-generated constructor setting them to a force true
default value of , , or , depending on the property type.

**Product Entity**

![EntityProduct](https://github.com/savasto/ikebanaStore/assets/95971050/49a6cb75-4084-4fb0-8be7-9e41ebe1e389)

**Bouquet Entity**

To declare the relationship between a Bouquet and its associated Product list, you annotate products
 with @ManyToMany. A Bouquet can have many Products objects, and an Product can be a part of many Bouquets.
![BouquetEntityJpaAnnotations](https://github.com/savasto/ikebanaStore/assets/95971050/64a07f8b-e705-4e68-9d75-4780249205f0)

**BouquetOrder Entity**

![BouquetOrderEntityJpaAnnotation](https://github.com/savasto/ikebanaStore/assets/95971050/5457867f-3a8e-4e86-8176-fb86129b9be7)


***

**Product Repository**

![ProductRepository](https://github.com/savasto/ikebanaStore/assets/95971050/96cc3a08-e4b6-482d-a0a5-4af11e9aee9e)

**Order Repository**

![OrderRepository](https://github.com/savasto/ikebanaStore/assets/95971050/fd1bf310-da10-4ab0-97e4-5705d9c97b10)



**H2**
1. When persisting objects to a database, it’s generally a good idea to have one field that uniquely
identifies the object.

private Long id;
private Date createdAt = new Date();
///

![1id](https://github.com/savasto/ikebanaStore/assets/95971050/afc89997-aa8c-429b-8421-ba74858ce08a)



2. H2 pom.xml dependency

![1H2PomDependency](https://github.com/savasto/ikebanaStore/assets/95971050/d136637f-2ff3-4282-b79c-f1d4bd3cef48)

3. By default, the database name is randomly generated. But that makes it hard to determine the
database URL if, for some reason, you need to connect to the database using the H2 Console
(which Spring Boot DevTools enables at ). So, it’s a good idea http://localhost:8080/h2-console
to pin down the database name by setting a couple of properties in : application.yml


![applicationPropertiesH2](https://github.com/savasto/ikebanaStore/assets/95971050/82605243-7c53-4829-a7e5-fef60e00e68a)



By setting the property to , we’re telling spring.datasource.generate-unique-name false
Spring to not generate a unique random value for the database name. Instead, it should use the
value set to the property. In this case, the database name will be spring.datasource.name
"ikebanacloud". Consequently, the database URL will be "jdbc:h2:mem:ikebanacloud".


***
H2-console without Data

![H2ConsoleWithoutData](https://github.com/savasto/ikebanaStore/assets/95971050/fe1a8030-faa0-43b7-b71c-130e80d13c7f)
