Consider the following OData query:

```
http://localhost/odata/Customers?$select=FirstName,LastName,DateOfBirth&$filter=DateOfBirth gt 1990-01-01&$orderby=LastName desc,FirstName
```

In this instance, 3 OData Query Options are specified:

* $select
* $filter
* $orderby

## Select

The `ODataQueryOptions.Select` property represents the `$select` query option and contains the following:

### Properties

Properties contains the property references (expressed as [`EdmProperty`](https://github.com/TrevorPilley/Net.Http.WebApi.OData/wiki/Entity-Data-Model#edmproperty) objects) used in the Customer entity set.

```csharp
queryOptions.Select.Properties.Count;               // 3 properties specified
queryOptions.Select.Properties[0].Name;             // "FirstName"
queryOptions.Select.Properties[1].Name;             // "LastName"
queryOptions.Select.Properties[2].Name;             // "DateOfBirth"
```

### Raw Value

Raw Value is the URL decoded original value from the query string.

```csharp
queryOptions.Select.RawValue;                       // "$select=FirstName,LastName,DateOfBirth"
```

## Filter

The `ODataQueryOptions.Filter` property represents the `$filter` query option and contains the following:

### Expression

The expression is an object graph which represents the query as `QueryNode` instances. There are a number of types of Query Node and the `QueryNodeKind` enumeration lists them. In our example above, we have a simple binary expression which would be represented as follows:

                (BinaryOperatorKind)
                  ------ gt ------
          (Left) |                | (Right)
             DateOfBirth      1990-01-01

Firstly we need to know what kind of expression we are dealing with.

```csharp
queryOptions.Filter.Expression.Kind;                // QueryNodeKind.BinaryOperator
// Cast the expression as the indicated kind
var binaryOperatorNode = ((BinaryOperatorNode)queryOptions.Filter.Expression);
```

#### Binary Operator Node

A Binary node has 3 properties, the left and right sides of the expression and an operator.

```csharp
binaryOperatorNode.Left;                            // The left query node
binaryOperatorNode.OperatorKind;                    // BinaryOperatorKind.GreaterThan (since we specified gt)
binaryOperatorNode.Right;                           // The right query node
```

We can then check the `QueryNodeKind` of the left and right expressions to know what to cast them as:

```csharp
binaryOperatorNode.Left.Kind;                       // QueryNodeKind.PropertyAccess
binaryOperatorNode.Right.Kind;                      // QueryNodeKind.Constant
```

#### Constant Node

A Constant node represents a value such as a date, string, integer etc and has 3 properties.

```csharp
constantNode.EdmType.Name;                          // EdmPrimitiveType.Date
constantNode.LiteralText;                           // 1990-01-01 *this is the URL decoded original value from the query string*
constantNode.Value;                                 // new DateTime(1990, 01, 01) *The .NET type representing the value*
```

#### Property Access Node

A property access node references the property references (expressed as an [`EdmProperty`](https://github.com/TrevorPilley/Net.Http.WebApi.OData/wiki/Entity-Data-Model#edmproperty) object) used in the Customer entity set.

```csharp
propertyAccessNode.Property.Name;                   // "DateOfBirth"
```

### Raw Value

Raw Value is the URL decoded original value from the query string.

```csharp
queryOptions.Filter.RawValue;                       // "$filter=DateOfBirth gt 1990-01-01"
```

## OrderBy

The `ODataQueryOptions.OrderBy` property represents the `$orderby` query option and contains the following:

### Properties

Properties contains the [`EdmProperty`](https://github.com/TrevorPilley/Net.Http.WebApi.OData/wiki/Entity-Data-Model#edmproperty) property references used in the Customer entity set contained within `OrderByProperty` objects.

```csharp
queryOptions.OrderBy.Properties.Count;              // 2 properties specified

queryOptions.OrderBy.Properties[0].Direction;       // OrderByDirection.Descending
queryOptions.OrderBy.Properties[0].Property;        // The Property is an EdmProperty (as per the Select properties)
queryOptions.OrderBy.Properties[0].Property.Name;   // LastName
queryOptions.OrderBy.Properties[0].RawValue;        // "LastName desc"

queryOptions.OrderBy.Properties[1].Direction;       // OrderByDirection.Ascending (ascending by default if not specified)
queryOptions.OrderBy.Properties[1].Property.Name;   // FirstName
queryOptions.OrderBy.Properties[1].RawValue;        // "FirstName"
```

### Raw Value

Raw Value is the URL decoded original value from the query string.

```csharp
queryOptions.OrderBy.RawValue;                      // "$orderby=LastName desc,FirstName"
```

Next: [Parsing Query Options using Query Binders]https://github.com/Net-Http-OData/Net.Http.WebApi.OData/wiki/Parsing-Query-Options-using-Query-Binders)