The library contains 3 base classes to help with parsing OData Queries. Although you do not have to use them, they are intended to make it easier to implement parsing logic. The classes are in the namespace `Net.Http.WebApi.OData.Query.Binders`.

## AbstractFilterBinder

Provides a template for binding the `FilterQueryOption`

```csharp
public class FilterBinder : AbstractFilterBinder
{
    private StringBuilder stringBuilder;

    public FilterBinder(StringBuilder stringBuilder)
    {
        this.stringBuilder = stringBuilder;
        this.stringBuilder.AppendLine("FILTER");
    }

    protected override void Bind(BinaryOperatorNode binaryOperatorNode)
    {
        base.Bind(binaryOperatorNode.Left);

        this.stringBuilder.AppendLine(binaryOperatorNode.OperatorKind.ToString());

        base.Bind(binaryOperatorNode.Right);
    }

    protected override void Bind(ConstantNode constantNode)
    {
        if (constantNode.EdmType == null)
        {
            this.stringBuilder.AppendLine("NULL");
        }
        else
        {
            this.stringBuilder.AppendLine(constantNode.Value.ToString());
        }
    }

    protected override void Bind(FunctionCallNode functionCallNode)
    {
        this.stringBuilder.AppendLine(functionCallNode.Name);

        foreach (var parameter in functionCallNode.Parameters)
        {
            base.Bind(parameter);
        }
    }

    protected override void Bind(PropertyAccessNode propertyAccessNode)
        => this.stringBuilder.AppendLine(propertyAccessNode.Property.Name);

    protected override void Bind(UnaryOperatorNode unaryOperatorNode)
    {
        this.stringBuilder.AppendLine(unaryOperatorNode.OperatorKind.ToString());

        base.Bind(unaryOperatorNode.Operand);
    }
}
```

## AbstractOrderByBinder

Provides a template for binding the `OrderByQueryOption`

```csharp
public class OrderByBinder : AbstractOrderByBinder
{
    private StringBuilder stringBuilder;

    public OrderByBinder(StringBuilder stringBuilder)
    {
        this.stringBuilder = stringBuilder;
        this.stringBuilder.AppendLine("ORDER BY");
    }

    protected override void Bind(OrderByProperty orderByProperty)
        => this.stringBuilder.AppendLine($"{orderByProperty.Property.Name} {orderByProperty.Direction}");
}
```

## AbstractSelectExpandBinder

Provides a template for binding the `SelectExpandQueryOption`

```csharp
public class SelectExpandBinder : AbstractSelectExpandBinder
{
    private StringBuilder stringBuilder;

    public SelectExpandBinder(StringBuilder stringBuilder)
    {
        this.stringBuilder = stringBuilder;
        this.stringBuilder.AppendLine("SELECT");
    }

    protected override void Bind(EdmProperty edmProperty)
        => this.stringBuilder.AppendLine(edmProperty.Name);
}
```

## Example Usage
```csharp
var stringBuilder = new StringBuilder();

var selectExpandBinder = new SelectExpandBinder(stringBuilder);
selectExpandBinder.Bind(queryOptions.Select);
selectExpandBinder.Bind(queryOptions.Expand);

var filterBinder = new FilterBinder(stringBuilder);
filterBinder.Bind(queryOptions.Filter);

var orderByBinder = new OrderByBinder(stringBuilder);
orderByBinder.Bind(queryOptions.OrderBy);
```