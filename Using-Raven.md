# Introduction
Raven is a mapping utility that can used to convert between instances of DTOs and your business model objects, such as ORM entities. See [Including Raven in your project](https://github.com/blackcrowsys/raven/wiki/Including-Raven-in-your-project) page on how to include it in your project.

# Terminology
## Schema and DTO class
The schema class defines how the class is mapped to another class. For our purpose, a schema class is the same as the DTO objects, where the mapping is defined. This helps reduce the amount of annotation clutter in your model object.

## Model
This is your business object, which may contain data and logic.
Usually, this cannot be used directly to transfer data. Hence, DTO objects are used.

# How to Map
You can take a look at the test source folder where there is an example of how to define mapping. There is the Schema.java, which is basically a POJO, used as a DTO object (ignore the naming of the class...), and Target.java, which represents our business model.

`@Mapping(value = Target.class)
public class Schema {

    @MapTo(fieldName = "value")
    private Integer v1;

    @MapTo(fieldName = "name")
    private String v2;

    @MapTo(fieldName = "amount", using = Converter.class, fromSchemaMethod = "stringToMoney", toSchemaMethod = "moneyToString")
    private String amount;

    private String valueNotCopied;`

Notice the following annotations on this class:

1. @Mapping(value = Target.class)
This couples the two classes together. It informs Raven how to convert between your DTO and model object. Currently, only one mapping is supported.

2. @MapTo(fieldName = "value") and @MapTo(fieldName = "name")
This is a simple one-to-one mapping **where the field type are the same**. Raven will simply copy the values of one object instance to that of the other. Notice that the field names do not have to have the same name, they can be different. As stated above, they must be of the same type.

3. @MapTo(fieldName = "amount", using = Converter.class, fromSchemaMethod = "stringToMoney", toSchemaMethod = "moneyToString")
When the field types are different, then a converter is required with two static methods. These methods will be used to convert between the two types. In this example, Converter.java is used with two methods, stringToMoney and moneyToString.

If there are no @MapTo annotation on a field, then that field is ignored in the one-to-one mapping. However, it may be used in the converter class to combine information from two or more fields.

# How to use Raven
Once the above schema has been defined, then it is fairly simple to generate an instance of both types:

`Schema aDTO = (Schema) ClassMapper.mapToSchema(Schema.class, target);`

to generate your DTO instance from your model.

`Target aModel = (Target) ClassMapper.mapFromSchema(schema);`

to generate your model instance from the DTO.