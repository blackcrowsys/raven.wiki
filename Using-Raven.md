# Introduction
Raven is a mapping utility that can save generating factory classes to convert between DTOs and your business model objects, such as ORM entities. See [Including Raven in your project](https://github.com/blackcrowsys/raven/wiki/Including-Raven-in-your-project) page on how to include it in your project.

# Terminology
## Schema and DTO class
The schema class defines how the class is mapped to another class. Usually, this will be the DTO (Data Transfer Object) object to reduce the amount of annotations in the model class, which may have various annotations, such as entity to relational table mapping.

## Model
This is your business object, an ORM mapping entity class, or any other object that may contain both data and logic.

# How to Map
You can take a look at the test source folder where there is an example of how to define mapping. There is the Schema.java, which is basically a POJO, used as a DTO object (ignore the naming of the class...).


`@Mapping(value = Target.class)`
`public class Schema {`

    `@MapTo(fieldName = "value")`
    `private Integer v1;`

    `@MapTo(fieldName = "name")`
    `private String v2;`

    `@MapTo(fieldName = "amount", using = Converter.class, fromSchemaMethod = "stringToMoney", toSchemaMethod = "moneyToString")`
    `private String amount;`

    `private String valueNotCopied;`
 `// getters and setters`

Notice the following annotations on this class:

1. @Mapping(value = Target.class)
This couples the two classes together. Basically, it tells Raven that an instance of Schema object is converted to an instance of Target object, and vice versa. Currently, only one mapping class is allowed.

2. @MapTo(fieldName = "value") and @MapTo(fieldName = "name")
This is a simple one-to-one mapping **where the field type are the same**. Raven will simply copy the values of one object instance to that of the other. Notice that the field names do not have to have the same name, they can be different. However, as stated above, they must be of the same type.

3. @MapTo(fieldName = "amount", using = Converter.class, fromSchemaMethod = "stringToMoney", toSchemaMethod = "moneyToString")
This is more complex example where the types are not the same. In the Schema class, it is of String, but in the Target class, it is of a Money type. This requires that a converter class exists with two static methods, one for converting from schema to target, and another to convert target to schema attributes. In this example, Converter.java is used with two methods, stringToMoney and moneyToString.
When types are not the same, then a converter class is required.

# How to use Raven
Once the above schema has been defined, then its fairly simple to generate an instance of both the schema class, or DTO, and the model:

`Schema aDTO = (Schema) ClassMapper.mapToSchema(Schema.class, target);`

to generate your DTO instance from your model.

`Target aModel = (Target) ClassMapper.mapFromSchema(schema);`

to generate your model instance from the DTO.

