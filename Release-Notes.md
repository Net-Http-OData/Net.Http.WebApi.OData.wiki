### 1.0.3
Released: 14th November 2013

* ODataRawQueryOptions.ToString() returns the original OData query from the request URI.

***

### 1.0.2
Released: 26th October 2013

* We now throw an exception for any unknown query options which are prefixed $.
* We now throw an exception for any unsupported query options (a valid query option which has not been set via the ODataValidationSettings.AllowedQueryOptions property) when validating ODataQueryOptions.
* We have added validation support for function calls in the $filter query option, this can be managed via the ODataValidationSettings.AllowedFunctions property.
* Added support for the tolower() function in a $filter query. e.g. $filter=tolower(CompanyName) eq 'microsoft'
* Added support for the toupper() function in a $filter query. e.g. $filter=toupper(CompanyName) eq 'MICROSOFT'

***

### 1.0.0
Released: 15th September 2013

* Initial Build - Extracted from MicroLite.Extensions.WebApi as a separate project.