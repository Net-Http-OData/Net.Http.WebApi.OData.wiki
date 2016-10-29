Welcome to the Net.Http.WebApi.OData wiki!

[![NuGet version](https://badge.fury.io/nu/Net.Http.WebApi.OData.svg)](http://badge.fury.io/nu/Net.Http.WebApi.OData)

**Net.Http.WebApi.OData** is a C# library which parses an OData query uri into an object model which can be used to query custom data sources which are not `IQueryable`. It was extracted from the [MicroLite.Extensions.WebApi](https://github.com/TrevorPilley/MicroLite.Extensions.WebApi) library into a separate project so that it could be easily used by other projects.

### Getting the OData Query Options

To use it in your own Web API, firstly install the nuget package `Install-Package Net.Http.WebApi.OData` and then in your controller, define a Get method which accepts a single parameter of `ODataQueryOptions`:

    public IEnumerable<MyClass> Get(ODataQueryOptions queryOptions)
    {
        // Implement query logic.
    }

### Validating the OData Query Options

You can use the `ODataValidationSettings` and the Validate extension method to validate the parameters:

    public IEnumerable<MyClass> Get(ODataQueryOptions queryOptions)
    {
        var validationSettings = new ODataValidationSettings
        {
            AllowedArithmeticOperators = AllowedArithmeticOperators.All,
            AllowedFunctions = AllowedFunctions.AllFunctions,
            AllowedLogicalOperators = AllowedLogicalOperators.All,
            AllowedQueryOptions = AllowedQueryOptions.Filter
                | AllowedQueryOptions.Format
                | AllowedQueryOptions.InlineCount
                | AllowedQueryOptions.OrderBy
                | AllowedQueryOptions.Select
                | AllowedQueryOptions.Skip
                | AllowedQueryOptions.Top,
            MaxTop = 50      
        };

        queryOptions.Validate(validationSettings);

        // Implement query logic.
    }

Validate will throw an `ODataException` if the `ODataQueryOptions` contain any values which the service does not allow based upon the specified validation settings.

### Using the OData Query Options

The `ODataQueryOptions` contains properties which can be interrogated to understand the specified query.

Consider the following OData query:

    http://localhost/api/Customers?$select=FirstName,LastName,DateOfBirth&$orderby=LastName desc,FirstName

The `ODataQueryOptions.Select` would be as follows:

    queryOptions.Select.RawValue;         // "$select=FirstName,LastName,DateOfBirth"
    queryOptions.Select.Properties.Count; // 3
    queryOptions.Select.Properties[0];    // "FirstName"
    queryOptions.Select.Properties[1];    // "LastName"
    queryOptions.Select.Properties[2];    // "DateOfBirth"

The `ODataQueryOptions.OrderBy` would be as follows:

    queryOptions.OrderBy.RawValue;                // "$orderby=LastName desc,FirstName"
    queryOptions.OrderBy.Properties.Count;        // 2

    queryOptions.OrderBy.Properties[0].Direction; // OrderByDirection.Descending
    queryOptions.OrderBy.Properties[0].Name;      // LastName
    queryOptions.OrderBy.Properties[0].RawValue;  // "LastName desc"

    queryOptions.OrderBy.Properties[1].Direction; // OrderByDirection.Ascending
    queryOptions.OrderBy.Properties[1].Name;      // FirstName
    queryOptions.OrderBy.Properties[1].RawValue;  // "FirstName"

### Supported OData Query Options

Net.Http.WebApi.OData is currently built to support OData 3.0, the [OData Query Options](http://www.odata.org/documentation/odata-version-3-0/odata-version-3-0-core-protocol/#1023_Querying_Collections) specify the following query options and Net.Http.WebApi.OData currently supports them if ticked:

#### $filter

##### Logical Operators

Operator|Net.Http.WebApi.OData 3.3.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
eq | Supported | Supported
ne | Supported | Supported
gt | Supported | Supported
ge | Supported | Supported
lt | Supported | Supported
le | Supported | Supported
and | Supported | Supported
or | Supported | Supported
not | Supported | Supported

##### Arithmetic Operators

Operator|Net.Http.WebApi.OData 3.3.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
add | Supported | Supported
sub | Supported | Supported
mul | Supported | Supported
div | Supported | Supported
mod | Supported | Supported

#### Grouping Operators

Operator|Net.Http.WebApi.OData 3.3.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
`()` Precedence Grouping | Supported | Supported

##### String Functions

Operator|Net.Http.WebApi.OData 3.3.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
substringof | Supported | _replaced by `contains`_
endswith | Supported | Supported
startswith | Supported | Supported
length | Supported | Supported
indexof | Supported | Supported
replace | Supported | Supported
substring | Supported | Supported
tolower | Supported | Supported
toupper | Supported | Supported
trim | Supported | Supported
concat | Supported | Supported
contains | _use `substringof`_ | Supported

##### Date Functions

Operator|Net.Http.WebApi.OData 3.3.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
year | Supported | Supported
month | Supported | Supported
day | Supported | Supported
hour | Supported | Supported
minute | Supported | Supported
second | Supported | Supported
now | - | Supported
mindatetime | - | Supported
maxdatetime | - | Supported
fractionalseconds | - | Supported

##### Math Functions

Operator|Net.Http.WebApi.OData 3.3.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
round | Supported | Supported
floor | Supported | Supported
ceiling | Supported | Supported

##### Type Functions

Operator|Net.Http.WebApi.OData 3.3.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
IsOf | Supported | Supported
Cast | Supported | Supported

#### $expand

Operator|Net.Http.WebApi.OData 3.3.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
`$expand=Orders` | Supported | Supported

#### $select

Operator|Net.Http.WebApi.OData 3.3.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
wildcard `$select=*` | Supported | Supported
properties `$select=Name, DateOfBirth` | Supported | Supported
nested properties `$select=Address.Postcode` | - | -

#### $orderby

Operator|Net.Http.WebApi.OData 3.3.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
asc `$orderby=Name asc` | Supported | Supported
desc `$orderby=Name desc` | Supported | Supported

#### $top

Operator|Net.Http.WebApi.OData 3.3.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
`$top=5` | Supported | Supported

#### $skip

Operator|Net.Http.WebApi.OData 3.3.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
`$skip=10` | Supported | Supported

#### $count

Operator|Net.Http.WebApi.OData 3.3.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
`$count=true` | _use `$inlinecount=allpages`_ | Supported
`$count=false` | _use `$inlinecount=none`_ | Supported

#### $inlinecount

Operator|Net.Http.WebApi.OData 3.3.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
`$inlinecount=allpages` | Supported | _replaced by `$count=true`_
`$inlinecount=none` | Supported | _replaced by `$count=false`_
#### $format

Operator|Net.Http.WebApi.OData 3.3.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
`$format=atom` | Supported | Supported
`$format=json` | Supported | Supported
`$format=xml` | Supported | Supported
`$format=...` where `...` is `application/?` | Supported | Supported