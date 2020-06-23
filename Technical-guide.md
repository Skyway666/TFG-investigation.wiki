# Introduction

This section contains all the information regarding the different objects that form the runtime library, and what their properties and methods represent. As a "technical guide" this page has a listed approach, meaning that there will be no explanatory text relating the objects nor examples.

If this is your first time using Mirror, I recommend that you first read the [runtime library](https://github.com/Skyway666/TFG-investigation/wiki/Runtime-library) page, and come back here if you need more information that what is provided here. 

Last but not least, I recommend directly reading the code in Reflection.h, since variable naming makes the code quite self explanatory.

# enum Type

## Definition

INSERT IMAGE OF DEFINITION

## Description

This enum represents most of the basic types in C++.

# struct TypeDef

## Definition

INSERT IMAGE OF DEFINITION

## Description

This enum represents complex C++ types.

## Properties

* `Type type`: Basic type of the property.
* `int arraySize`: Array size in memory. If set to -1, the property is not an array. The type of the array is defined by the rest of variables.
* `bool isPointer`: Indicates if the variable is a pointer or not.
* `const char* objectName`: If `type` is `Type::OBJECT`, this indicates the name of the object. Otherwise is set to `nullptr`.

## Constructors

* `TypeDef(Type type)`: Basic variable.
* `TypeDef(Type type, int arraySize)`: Array of basic variables.
* `TypeDef(Type type, bool isPointer)`: Pointer to basic variable.
* `TypeDef(Type type, int arraySize, bool isPointer)`: Array of pointers to basic variables.

* `TypeDef(Type type, const char* objectName)`: Object variable.
* `TypeDef(Type type, const char* objectName, int arraySize)`: Array of objects.
* `TypeDef(Type type, const char* objectName, bool isPointer)`: Pointer to an object.
* `TypeDef(Type type, const char* objectName, int arraySize, bool isPointer)`: Array of pointers to objects.

## Methods

* `operator==(TypeDef)`: Compares two TypeDef, returning true if all of their properties are the same.
* `isArrayOf(TypeDef)`: Returns true if the TypeDef is an array of the TypeDef passed as argument, regardless of the arraySize.