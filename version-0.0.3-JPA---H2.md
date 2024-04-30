version 0.0.3 JPA + H2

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

![2ApplicationPropertiesDBName](https://github.com/savasto/ikebanaStore/assets/95971050/4e15a7ce-67c8-4a8a-a664-c1fcdd56d615)

By setting the property to , we’re telling spring.datasource.generate-unique-name false
Spring to not generate a unique random value for the database name. Instead, it should use the
value set to the property. In this case, the database name will be spring.datasource.name
"ikebanacloud". Consequently, the database URL will be "jdbc:h2:mem:ikebanacloud".