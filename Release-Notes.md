### 2.0.0
Released: 29th April 2014

* [#24](https://github.com/TrevorPilley/Net.Http.WebApi.OData/issues/24) - Make ODataValidationSettings a struct
* [#26](https://github.com/TrevorPilley/Net.Http.WebApi.OData/issues/26) - Add support for the null literal
* [#27](https://github.com/TrevorPilley/Net.Http.WebApi.OData/issues/27) - The FilterExpressionParser doesn't support negative values for double, decimal or single
* Set min version of Microsoft.AspNet.WebApi.Client dependency to 4.0.20710
* Changed OrderByQueryOption.Properties from ICollection to IList

***

### 1.0.5
Released: 29th January 2014

* Minor internal tweaks to improve performance and reduce unnecessary object allocations
* Improved the exception message thrown by BinaryOperatorKindParser

***

### 1.0.4
Released: 16th November 2013

* Added support for the length() function in a $filter query. e.g. $filter=length(CompanyName) eq 19
* Added support for the trim() function in a $filter query. e.g. $filter=trim(CompanyName) eq 'Microsoft'
* Added support for the round() function in a $filter query. e.g. $filter=round(Price) eq 20
* Added support for the floor() function in a $filter query. e.g. $filter=floor(Price) eq 20
* Added support for the ceiling() function in a $filter query. e.g. $filter=ceiling(Price) eq 20

***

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