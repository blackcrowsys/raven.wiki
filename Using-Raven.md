# Introduction
Raven is a mapping utility that can save generating factory classes to convert between DTOs and your business model objects, such as ORM entities. See [Including Raven in your project](https://github.com/blackcrowsys/raven/wiki/Including-Raven-in-your-project) page on how to include it in your project.

# Terminology
## Schema and DTO class
The schema class defines how the class is mapped to another class. Usually, this will be the DTO (Data Transfer Object) object to reduce the amount of annotations in the model class, which may have various annotations, such as entity to relational table mapping.

## Model
This is your business object, an ORM mapping entity class, or any other object that may contain both data and logic.

# How to Map
You can take a look at the test source folder where there is an example of how to define mapping. There is the Schema.java, which is basically a POJO, used as a DTO object (ignore the naming of the class...).


`@Mapping(value = Target.class)
public class Schema {

    @MapTo(fieldName = "value")
    private Integer v1;

    @MapTo(fieldName = "name")
    private String v2;

    @MapTo(fieldName = "amount", using = Converter.class, fromSchemaMethod = "stringToMoney", toSchemaMethod = "moneyToString")
    private String amount;

    private String valueNotCopied;
...
}
`
