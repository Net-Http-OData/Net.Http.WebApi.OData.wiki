Welcome to the Net.Http.WebApi.OData wiki!

Net.Http.WebApi.OData is a C# library which parses an OData query uri into an object model which can be used to query custom data sources which are not IQueryable. It was extracted from the MicroLite.Extensions.WebApi library into a separate project so that it could be easily used by other projects.

To use it in your own Web API, firstly install the nuget package `Install-Package Net.Http.WebApi.OData` and then in your controller, define a Get method which accepts a single parameter of `ODataQueryOptions`:

    public IEnumerable<MyClass> Get(ODataQueryOptions queryOptions)
    {
        // Implement query logic.
    }

You can use the `ODataValidationSettings` and the Validate extension method to validate the parameters:

    var validationSettings = new ODataValidationSettings
    {
        AllowedFunctions = AllowedFunctions.SubstringOf 
            | AllowedFunctions.StartsWith,
        AllowedQueryOptions = AllowedQueryOptions.Select
            | AllowedQueryOptions.Filter
            | AllowedQueryOptions.OrderBy
            | AllowedQueryOptions.Skip
            | AllowedQueryOptions.Top,
        MaxTop = 50        
    };

    queryOptions.Validate(validationSettings);

Validate will throw an ODataException if the ODataQueryOptions contain any values which the service does not allow based upon the specified validation settings.

The `ODataQueryOptions` contains properties which can be interrogated to understand the specified query.

Consider the following OData query:

    http://localhost/api/Customers?$select=FirstName,LastName,DateOfBirth

The `ODataQueryOptions.Select` would be as follows:

    queryOptions.Select.RawValue; // "$select=FirstName,LastName,DateOfBirth"
    queryOptions.Select.Properties.Count; // 3
    queryOptions.Select.Properties[0]; // "FirstName"
    queryOptions.Select.Properties[1]; // "LastName"
    queryOptions.Select.Properties[2]; // "DateOfBirth"