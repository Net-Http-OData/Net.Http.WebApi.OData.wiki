You can use the `ODataValidationSettings` and the Validate extension method to validate the parameters:

```csharp
public IEnumerable<MyClass> Get(ODataQueryOptions queryOptions)
{
    var validationSettings = new ODataValidationSettings
    {
        AllowedArithmeticOperators = AllowedArithmeticOperators.All,
        AllowedFunctions = AllowedFunctions.AllFunctions,
        AllowedLogicalOperators = AllowedLogicalOperators.All,
        AllowedQueryOptions = AllowedQueryOptions.Filter
            | AllowedQueryOptions.Format
            | AllowedQueryOptions.Count // InlineCount in OData 3.0
            | AllowedQueryOptions.OrderBy
            | AllowedQueryOptions.Select
            | AllowedQueryOptions.Skip
            | AllowedQueryOptions.Top,
        MaxTop = 50      
    };

    queryOptions.Validate(validationSettings);

    // Implement query logic.
}
```

Validate will throw an `HttpResponseException` with either `HttpStatusCode.NotImplemented` or `HttpStatusCode.BadRequest` if the `ODataQueryOptions` contain any values which the service does not allow based upon the specified validation settings.

Next: [Parsing Query Options](https://github.com/TrevorPilley/Net.Http.WebApi.OData/wiki/Parsing-Query-Options)