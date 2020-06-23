# Introduction

This section contains all the information regarding the different objects that form the runtime library, and what their properties and methods represent. As a "technical guide" this page has a listed approach, meaning that there will be no explanatory text relating the objects nor examples.

If this is your first time using Mirror, I recommend that you first read the [runtime library](https://github.com/Skyway666/TFG-investigation/wiki/Runtime-library) page, and come back here if you need more information that what is provided here. 

Last but not least, I recommend directly reading the code in Reflection.h, since variable naming makes the code quite self explanatory.

# Index

- [Type](https://github.com/Skyway666/TFG-investigation/wiki/Technical-guide#enum-type)
- [TypeDef](https://github.com/Skyway666/TFG-investigation/wiki/Technical-guide#struct-typedef)
- [Property](https://github.com/Skyway666/TFG-investigation/wiki/Technical-guide#struct-property)
- [MethodDef](https://github.com/Skyway666/TFG-investigation/wiki/Technical-guide#struct-methoddef)
- [Method](https://github.com/Skyway666/TFG-investigation/wiki/Technical-guide#struct-method)
- [MethodDataHolder](https://github.com/Skyway666/TFG-investigation/wiki/Technical-guide#struct-methoddataholder)
- [TypeInfo](https://github.com/Skyway666/TFG-investigation/wiki/Technical-guide#class-typeinfo)

# enum Type

## Description

This enum represents most of the basic types in C++.

## Enum

* `NULL_TYPE`
* `VOID`
* `INT`
* `CHAR`
* `BOOL`
* `OBJECT`

# struct TypeDef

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

# struct Property

## Description

Represents a property in a C++ object.

## Properties

* `const char* name`: Name of the property.
* `TypeDef type`: Type of the property.
* `size_t offset`: Offset in memory of the property.

## Constructors

* `Property(const char* name, int offset, TypeDef type)`: Initializes all the properties at once.

# struct MethodDef

## Definition

Represents a C++ method.

## Properties

* `int argumentCount`: Number of arguments of the method.
* `Type returnType`: Return type of the method.
* `Type arguments[MAX_ARGUMENTS]`: Types of the arguments of the method.
* `const char* name`: Name of the method.

## Methods

* `operator==(MethodDef)`: Returns true if all of the properties of the MethodDef are the same.
* `clear()`: Sets all the properties of the MethodDef to their initialization value.

# struct Method

## Definition

This represents the way to invoke reflected methods that Mirror uses.

## Properties

* `void(*function_wrapper)(void)`: Pointer to the function wrapper of the method. *WARNING:* This is intended to be used only for internal purposes. If used, do at own risk.
* `MethodDef def`: Definition of the method which will be called when invoking the function wrapper.

# struct MethodDataHolder

## Definition

This object represents a container of data which will be used when invoking methods.

## Properties

* `void* instancePointer`: Pointer to the object instance where the method will be called on.
* `void* returnPointer`: Pointer to the variable where the return value of the object will be stored, after calling it.
* `void* argumentPointers`: Array of pointers which value will be passed as arguments when calling the method.
* `int argumentPointerCount`: Amount of argumentPointers stored.

## Method

* `void PushReturnPointer(void*)`: Sets the returnPointer.
* `void PushArgument(void*)`: Adds a pointer in the argumentPointers array.

# class TypeInfo

## Definition

Represents all the metadata of a C++ object.

## Properties

* `const char* name`: Name of the object.
* `int propertyCount`: Amount of properties in the object.
* `Property properties[MAX_PROPERTIES]`: Array with all the properties of the object.
* `int methodCount`: Amount of methods in the object.
* `Method methods[MAX_METHODS]`: Array with all the Methods of the object.
* `MethodDataHolder methodDataHolder`: Used by the TypeInfo instance when invoking methods.

## Methods

### Property type getter

* `TypeDef getPropertyType(const char* name)`: Given the name of a property, returns its type.

### Property getter

* `Property getPropertyType(const char* name)`: Given the name of a property, returns it.

### Value getters

* `int getIntegerValue(void* instance_ptr, const char* name)`: Given the name of a property and a pointer to an instance of the object that TypeInfo represents, retreives the integer value of said property.
* `bool getBoolValue(void* instance_ptr, const char* name)`: Given the name of a property and a pointer to an instance of the object that TypeInfo represents, retreives the bool value of said property.
* `char getCharValue(void* instance_ptr, const char* name)`: Given the name of a property and a pointer to an instance of the object that TypeInfo represents, retreives the character value of said property.
* `void getArrayValue(void* instance_ptr, const char* name, void* output_array)`: Given the name of a property and a pointer to an instance of the object that TypeInfo represents, copies said array into the memory pointed out by output_array.
* `char* getStringValue(void* instance_ptr, const char* name)`: Given the name of a property and a pointer to an instance of the object that TypeInfo represents, retreives the char* value of said property.
* `void* getPointerValue(void* instance_ptr, const char* name)`: Given the name of a property and a pointer to the instance of the object that TypeInfo represents, returns the void* value of said property.
* `void* getPropertyPointer`: Given the name of a property and a pointer to the instance of the object that TypeInfo represents, returns a void* to said property.


### Method getters

* `Method getMethodByString(const char* name)`: Given a name, returns the first declared method with said name.
* `Method getMethodByDef(MethodDef def)`: Given a method definition, returns the method which fits said definition.

### Invoke 

* `void Invoke(void* instance_ptr, const char* name)`: Uses `getMethodByString` and calls the found method. It will use the parameters set in the `methodDataHolder` of the TypeInfo instance
* `void Invoke(void* instance_ptr, MethodDef def)`: Uses `getMethodByDef` and calls the found method. It will use the parameters set in the `methodDataHolder` of the TypeInfo instance




