Welcome to the Net.Http.WebApi.OData wiki!

[![NuGet version](https://badge.fury.io/nu/Net.Http.WebApi.OData.svg)](http://badge.fury.io/nu/Net.Http.WebApi.OData)

**Net.Http.WebApi.OData** is a C# library which parses an OData query uri into an object model which can be used to query custom data sources which are not `IQueryable`.

### Configuration

    public static class WebApiConfig
    {
        public static void Register(HttpConfiguration config)
        {
            // Configure routes, etc

            // Build the OData Entity Data Model
            var entityDataModelBuilder = new EntityDataModelBuilder();
            entityDataModelBuilder.RegisterEntitySet<Category>("Categories");
            entityDataModelBuilder.RegisterEntitySet<Product>("Products");
            entityDataModelBuilder.BuildModel();
        }
    }

### Getting the OData Query Options

To use it in your own Web API, firstly install the nuget package `Install-Package Net.Http.WebApi.OData` and then in your controller, define a Get method which accepts a single parameter of `ODataQueryOptions`:

    public IEnumerable<MyClass> Get(ODataQueryOptions queryOptions)
    {
        // Implement query logic.
    }
