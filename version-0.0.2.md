version 0.0.2

Validation

The Validation API offers several annotations that can be placed on properties of domain objects
to declare validation rules. Hibernate’s implementation of the Validation API adds even more
validation annotations. Both can be added to a project by adding the Spring Validation starter to
the build. The "Validation" checkbox in the Spring Boot Starters wizard will get the job done,
but if you prefer manually editing your build, the following entry in the Maven pom.xml file will
do the trick:
2.3 Validating form input

<dependency>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-starter-validation</artifactId>
</dependency>

To apply validation in Spring MVC, you need to:
1. Add the Spring Validation starter to the build (pom.xml).
2. Declare validation rules on the class that is to be validated: specifically, the Bouquet class.
3. Specify that validation should be performed in the controller methods that require
validation: specifically, the ’s method and DesignBouquetController processBouquet()
OrderController processOrder() ’s method.
4. Modify the form views to display validation errors.


***
1. ![validationPom](https://github.com/savasto/ikebanaStore/assets/95971050/60b6e3e4-0f7b-42c3-ab4b-d94ad3159a40)

***
2. 

As you can see, the property is annotated with . This annotation ccNumber @CreditCardNumber
declares that the property’s value must be a valid credit card number that passes the Luhn
algorithm check ( ). This prevents user mistakes and https://en.wikipedia.org/wiki/Luhn_algorithm
deliberately bad data but doesn’t guarantee that the credit card number is actually assigned to an
account or that the account can be used for charging.

 there’s no ready-made annotation for validating the MM/YY format of the
ccExpiration @Pattern property. We have applied the annotation, providing it with a regular
expression that ensures that the property value adheres to the desired format. for check out the many online regular
expression guides https://www.regular-expressions.info/

Finally, the property is annotated with to ensure that the value contains exactly ccCVV @Digits
three numeric digits.
All of the validation annotations include a attribute that defines the message you’ll message
display to the user if the information they enter doesn’t meet the requirements of the declared
validation rules.

![BouquetValidation](https://github.com/savasto/ikebanaStore/assets/95971050/149317b9-938c-4bf3-b5db-d0d3b428bbff)

![BouquetOrderValidation](https://github.com/savasto/ikebanaStore/assets/95971050/2dedcaf2-7aea-4af0-ae2f-9c1117cfabcf)

***



3. In both cases, the method will be allowed to process the submitted data if there are no validation
errors. If there are validation errors, the request will be forwarded to the form view to give the
user a chance to correct their mistakes.

![BouquetControllerValidation](https://github.com/savasto/ikebanaStore/assets/95971050/13f34463-dd68-4b78-8942-58b1fbac7a74)
![OrderControllerValidation](https://github.com/savasto/ikebanaStore/assets/95971050/416eb714-869f-40f4-b7eb-596e875f516f)



***


4. Thymeleaf offers convenient access to the object via the property and with its Errors fields
th:errors attribute. For example, to display validation errors on the credit card number field,
you can add a element that uses these error references to the order form template, as <span>
follows.

Aside from a attribute that can be used to style the error so that it catches the user’s class
attention, the element uses a attribute to decide whether or not to display the <span> th:if
<span> fields hasErrors() . The property’s method checks if there are any errors in the
ccNumber <span> field. If so, the will be rendered.

The attribute references the field and, assuming there are errors for that th:errors ccNumber
field, it will replace the placeholder content of the element with the validation message.
![orderFormHtmlValidation](https://github.com/savasto/ikebanaStore/assets/95971050/4e0593ca-33d3-4182-95c8-1656471e2d5d)
![localhostOrdersValidationCheck](https://github.com/savasto/ikebanaStore/assets/95971050/1292ecf1-0606-4601-a2a0-1522e0a8d66b)



    