The Entity Data Model describes the objects used in the API. The classes are in the namespace `Net.Http.WebApi.OData.Model`.

## EntityDataModelBuilder

The class used to build the Entity Data Model, to be used in the application startup (see [configuration](https://github.com/TrevorPilley/Net.Http.WebApi.OData/wiki#configuration))

## EntityDataModel

### Current

The static `EntityDataModel.Current` property provides access to the model which was built by the `EntityDataModelBuilder`.

### EntitySets

The dictionary of types represented in the API, the key is the name of the entity set and the value is the `EdmComplexType`.

### FilterFunctions

The filter functions provided by the service (used by the [Metadata Document](https://github.com/TrevorPilley/Net.Http.WebApi.OData/wiki/Metadata-Document))

### SupportedFormats

The formats supported by the service (used by the [Metadata Document](https://github.com/TrevorPilley/Net.Http.WebApi.OData/wiki/Metadata-Document))

## EdmType

Represents a type in the Entity Data Model.

### ClrType

The CLR type represented by the EdmType.

### FullName

The full name of the type in the Entity Data Model.

### Name

The name of the type in the Entity Data Model.

## EdmCollectionType

Extends `EdmType` to represent a collection type in the Entity Data Model.

### ContainedType

The `EdmType` type contained in the collection.

## EdmComplexType

Extends `EdmType` to represent a complex type in the Entity Data Model.

### BaseType

The `EdmType` from which the current `EdmComplexType` directly inherits.

### Properties

A collection of `EdmProperty` items which represent the properties of the type in the Entity Data Model.

## EdmPrimitiveType

Extends `EdmType` to represent a primitive type (e.g. Int32, Boolean) in the Entity Data Model.

## EdmProperty

Represents an entity property in the Entity Data Model.

### DeclaringType

The `EdmComplexType` in the Entity Data Model which declares the property.

### Name

The name of the property in the Entity Data Model.

### PropertyType

The `EdmType` of the property in the Entity Data Model (this could be either an `EdmComplexType` or `EdmPrimitiveType`).