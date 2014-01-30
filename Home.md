Welcome to the Net.Http.WebApi.OData wiki!

Net.Http.WebApi.OData is a C# library which parses an OData query uri into an object model which can be used to query custom data sources which are not IQueryable. It was extracted from the MicroLite.Extensions.WebApi library into a separate project so that it could be easily used by other projects.

### Getting the OData Query Options

To use it in your own Web API, firstly install the nuget package `Install-Package Net.Http.WebApi.OData` and then in your controller, define a Get method which accepts a single parameter of `ODataQueryOptions`:

    public IEnumerable<MyClass> Get(ODataQueryOptions queryOptions)
    {
        // Implement query logic.
    }

### Validating the OData Query Options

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

### Using the OData Query Options

The `ODataQueryOptions` contains properties which can be interrogated to understand the specified query.

Consider the following OData query:

    http://localhost/api/Customers?$select=FirstName,LastName,DateOfBirth

The `ODataQueryOptions.Select` would be as follows:

    queryOptions.Select.RawValue; // "$select=FirstName,LastName,DateOfBirth"
    queryOptions.Select.Properties.Count; // 3
    queryOptions.Select.Properties[0]; // "FirstName"
    queryOptions.Select.Properties[1]; // "LastName"
    queryOptions.Select.Properties[2]; // "DateOfBirth"

### Supported OData Query Options

The [OData Query Options](http://www.odata.org/documentation/odata-v3-documentation/odata-core/#1023_Querying_Collections) specify a number of query options, Net.Http.WebApi.OData currently supports the following (the version in brackets is the version of Net.Http.WebApi.OData that adds support):

#### $filter (1.0.0 +)

##### Logical Operators

* eq (1.0.0 +)
* ne (1.0.0 +)
* gt (1.0.0 +)
* ge (1.0.0 +)
* lt (1.0.0 +)
* le (1.0.0 +)
* and (1.0.0 +)
* or (1.0.0 +)
* not (1.0.0 +)

##### Arithmetic Operators

* add (not supported)
* sub (not supported)
* mul (not supported)
* div (not supported)
* mod (not supported)

##### String Functions

* substringof (1.0.0 +)
* endswith (1.0.0 +)
* startswith (1.0.0 +)
* length (1.0.4 +)
* indexof (not supported)
* replace (not supported)
* substring (not supported)
* tolower (1.0.1 +)
* toupper (1.0.1 +)
* trim (1.0.4 +)
* concat (not supported)

##### Date Functions

* day (1.0.1 +)
* hour (not supported)
* minute (not supported)
* month (1.0.1 +)
* second (not supported)
* year (1.0.1 +)

##### Math Functions

* round (1.0.4 +)
* floor (1.0.4 +)
* ceiling (1.0.4 +)

##### Type Functions

* IsOf (not supported)

#### $expand (not supported)
#### $select (1.0.0 +)
#### $orderby (1.0.0 +)
#### $top (1.0.0 +)
#### $skip (1.0.0 +)
#### $inlinecount (1.0.0 +)
#### $format (1.0.0 +)