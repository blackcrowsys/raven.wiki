# Raven - A DTO/Model Mapping Utility

## What is a DTO/Model Mapper?

A model, is a business object, or a data access object, that may contain both data and logic, or a ORM object. A DTO is an object that carries data between processes. As such, a DTO may contain informatoin from more than one model object. Raven simplifies the mapping between business objects and DTOs using annotations.

## Why is a Mapper required?

There are a few ways in which software engineers can use DTOs:
Use models directly. For example, there are some frameworks which map entities to JSON objects without having to write additional code.
Use factories that convert entities to DTOs and vice versa. In some cases, it is a usually a direct translation using getters and setters. Bean utilities can be used to save writing boiler-plate code.
Above methods work fine when the mapping is a simple one, but has the following disadvantages:
1. Engineers have to write additional code to map business models to DTO, some of which can be quite tedious.
2. Sometimes, it is not obvious how business objects are mapped to DTOs.

Raven grew out of a desire to simplify this mapping between DTOs and business objects using annotations.
