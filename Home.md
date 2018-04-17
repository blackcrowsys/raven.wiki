# Raven - A DTO/Model Mapping Utility

## What is a DTO/Model Mapper?
A model, in the context of this article, is simply a business object, or a data access object, that may contain both data and logic, or may simply be an ORM object.
A DTO is usually used an object that is used "to carry data between processes," and as such, may contain data from one or more objects.
A Mapper, such as Raven, simply allows for mapping between your DTOs and your model/business objects. As an example, we may have entity objects that are mapped to database tables. However, the information in these entities may not lend themselves to be used directly, or unchanged, in presenting it to a web browser. So, we will use DTOs to convert the entity to an object that can be used for presentation.

## Why is a Mapper required?
There are a few ways in which software engineers can use DTOs:
1. Use the entities directly - there are now a number of frameworks, such as Spring, that allows for a direct conversion between an entity a JSON object.
2. Use factories that convert entities to DTOs and vice versa. In some cases, it is a usually a direct translation using getters and setters. Bean utilities can be used to save boiler-plate code when the property names match.

In each of the above cases, there are instances where additional coding is required to convert data, for example, when the DTO contains information from more than one entity, or when the entity contains a property that is not a simple primitive-type property, such as a string, but contains additional business logic.

Raven grew out of a desire to simplify this mapping between DTOs and business objects. 