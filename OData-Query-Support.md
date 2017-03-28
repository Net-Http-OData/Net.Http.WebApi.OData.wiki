The following parts of the OData specification are supported (or not) by the library.

#### $filter

##### Logical Operators

Operator|Net.Http.WebApi.OData 3.5.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
eq | implemented | implemented
ne | implemented | implemented
gt | implemented | implemented
ge | implemented | implemented
lt | implemented | implemented
le | implemented | implemented
and | implemented | implemented
or | implemented | implemented
not | implemented | implemented
has | _not in spec_ | not implemented (yet)

##### Arithmetic Operators

Operator|Net.Http.WebApi.OData 3.5.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
add | implemented | implemented
sub | implemented | implemented
mul | implemented | implemented
div | implemented | implemented
mod | implemented | implemented

#### Grouping Operators

Operator|Net.Http.WebApi.OData 3.5.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
`()` Precedence Grouping | implemented | implemented

##### String Functions

Operator|Net.Http.WebApi.OData 3.5.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
substringof | implemented | _not in spec (use `contains`)_
endswith | implemented | implemented
startswith | implemented | implemented
length | implemented | implemented
indexof | implemented | implemented
replace | implemented | implemented
substring | implemented | implemented
tolower | implemented | implemented
toupper | implemented | implemented
trim | implemented | implemented
concat | implemented | implemented
contains | _not in spec (use `substringof`)_ | implemented

##### Date Functions

Operator|Net.Http.WebApi.OData 3.5.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
day | implemented | implemented
days | not implemented | not implemented
hour | implemented | implemented
minute | implemented | implemented
minutes | not implemented | not implemented
month | implemented | implemented
months | not implemented | not implemented
second | implemented | implemented
seconds | not implemented | not implemented
year | implemented | implemented
years | not implemented | not implemented
now | _not in spec_ | implemented
mindatetime | _not in spec_ | implemented
maxdatetime | _not in spec_ | implemented
fractionalseconds | _not in spec_ | implemented

##### Math Functions

Operator|Net.Http.WebApi.OData 3.5.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
round | implemented | implemented
floor | implemented | implemented
ceiling | implemented | implemented

##### Type Functions

Operator|Net.Http.WebApi.OData 3.5.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
IsOf | implemented | implemented
Cast | implemented | implemented

#### $count

Operator|Net.Http.WebApi.OData 3.5.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
`$count=true` | _not in spec (use `$inlinecount=allpages`)_ | implemented
`$count=false` | _not in spec (use `$inlinecount=none`)_ | implemented

#### $expand

Operator|Net.Http.WebApi.OData 3.5.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
`$expand=Orders` | implemented | implemented

#### $format

Operator|Net.Http.WebApi.OData 3.5.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
`$format=atom` | implemented | implemented
`$format=json` | implemented | implemented
`$format=xml` | implemented | implemented
`$format=...` where `...` is `application/?` | implemented | implemented

#### $inlinecount

Operator|Net.Http.WebApi.OData 3.5.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
`$inlinecount=allpages` | implemented | _not in spec (replaced by `$count=true`)_
`$inlinecount=none` | implemented | _not in spec (replaced by `$count=false`)_

#### $orderby

Operator|Net.Http.WebApi.OData 3.5.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
asc `$orderby=Name asc` | implemented | implemented
desc `$orderby=Name desc` | implemented | implemented

#### $select

Operator|Net.Http.WebApi.OData 3.5.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
wildcard `$select=*` | implemented | implemented
properties `$select=Name, DateOfBirth` | implemented | implemented
nested properties `$select=Address.Postcode` | not implemented | not implemented

#### $skip

Operator|Net.Http.WebApi.OData 3.5.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
`$skip=10` | implemented | implemented

#### $top

Operator|Net.Http.WebApi.OData 3.5.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
`$top=5` | implemented | implemented

#### Entity Key

URI Path|Net.Http.WebApi.OData 3.5.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
`/Products(1)` | not implemented | not implemented

#### Single Property

URI Path|Net.Http.WebApi.OData 3.5.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
`/Products(1)/Name` | not implemented | not implemented

#### $value

URI Path|Net.Http.WebApi.OData 3.5.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
`/Products(1)/Name/$value` | not implemented | not implemented

#### $links

URI Path|Net.Http.WebApi.OData 3.5.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
`/Products(0)/$links/Orders` | not implemented | not implemented

#### $count (collection)

URI Path|Net.Http.WebApi.OData 3.5.x|Net.Http.WebApi.OData 4.x
--- | --- | ---
`/Products/$count` | not implemented | not implemented 
`/Products/$count gt 0` | not implemented | not implemented 