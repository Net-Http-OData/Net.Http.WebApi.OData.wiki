Welcome to the Net.Http.WebApi.OData wiki!

**Net.Http.WebApi.OData** is a C# library which parses an OData query uri into an object model which can be used to query custom data sources which are not `IQueryable`. It was extracted from the [MicroLite.Extensions.WebApi](https://github.com/TrevorPilley/MicroLite.Extensions.WebApi) library into a separate project so that it could be easily used by other projects.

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
        AllowedArithmeticOperators = AllowedArithmeticOperators.All,
        AllowedFunctions = AllowedFunctions.Day
            | AllowedFunctions.EndsWith
            | AllowedFunctions.Month
            | AllowedFunctions.Replace
            | AllowedFunctions.StartsWith
            | AllowedFunctions.Substring
            | AllowedFunctions.SubstringOf
            | AllowedFunctions.ToLower
            | AllowedFunctions.ToUpper
            | AllowedFunctions.Year,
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

Validate will throw an `ODataException` if the `ODataQueryOptions` contain any values which the service does not allow based upon the specified validation settings.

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

The [OData Query Options](http://www.odata.org/documentation/odata-version-3-0/odata-version-3-0-core-protocol/#1023_Querying_Collections) specify the following query options. Net.Http.WebApi.OData currently supports them if ticked:

#### $filter

##### Logical Operators

- [x] eq
- [x] ne
- [x] gt
- [x] ge
- [x] lt
- [x] le
- [x] and
- [x] or
- [ ] not

##### Arithmetic Operators

- [x] add
- [x] sub
- [x] mul
- [x] div
- [x] mod

#### Grouping Operators

- [ ] `()` Precedence Grouping

##### String Functions

- [x] substringof
- [x] endswith
- [x] startswith
- [x] length
- [x] indexof
- [x] replace
- [x] substring
- [x] tolower
- [x] toupper
- [x] trim
- [ ] concat

##### Date Functions

- [x] year
- [x] month
- [x] day
- [x] hour
- [x] minute
- [x] second

##### Math Functions

- [x] round
- [x] floor
- [x] ceiling

##### Type Functions

- [ ] IsOf
- [ ] Cast

#### $expand

- [ ] `$expand=Orders`

#### $select

- [x] wildcard `$select=*`
- [x] properties `$select=Name, DateOfBirth`
- [ ] nested properties `$select=Address.Postcode`

#### $orderby

- [x] asc `$orderby=Name asc`
- [x] desc `$orderby=Name desc`

#### $top

- [x] `$top=5`

#### $skip

- [x] `$skip=10`

#### $inlinecount

- [x] `$inlinecount=allpages`
- [x] `$inlinecount=none`

#### $format

- [x] `$format=atom`
- [x] `$format=json`
- [x] `$format=xml`
- [x] `$format=...` where `...` is `application/?`