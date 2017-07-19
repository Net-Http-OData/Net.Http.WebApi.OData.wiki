The following parts of the OData specification are supported (or not) by the library.

## $count / $inlinecount

Operator|Net.Http.WebApi.OData 4.x
--- | ---
`$count=true` | implemented
`$count=false` | implemented

## $expand

Operator|Net.Http.WebApi.OData 4.x
--- | ---
`$expand=Orders` | implemented

## $filter

### Logical Operators

Operator|Net.Http.WebApi.OData 4.x
--- | ---
eq | implemented
ne | implemented
gt | implemented
ge | implemented
lt | implemented
le | implemented
and | implemented
or | implemented
not | implemented
has | implemented

### Arithmetic Operators

Operator|Net.Http.WebApi.OData 4.x
--- | ---
add | implemented
sub | implemented
mul | implemented
div | implemented
mod | implemented

### Grouping Operators

Operator|Net.Http.WebApi.OData 4.x
--- | ---
`()` Precedence Grouping | implemented

### String Functions

Operator|Net.Http.WebApi.OData 4.x
--- | ---
contains | implemented
endswith | implemented
startswith | implemented
length | implemented
indexof | implemented
replace | implemented
substring | implemented
tolower | implemented
toupper | implemented
trim | implemented
concat | implemented

### Date Functions

Operator|Net.Http.WebApi.OData 4.x
--- | ---
day | implemented
days | not implemented
hour | implemented
minute | implemented
minutes | not implemented
month | implemented
months | not implemented
second | implemented
seconds | not implemented
year | implemented
years | not implemented
now | implemented
mindatetime | implemented
maxdatetime | implemented
fractionalseconds | implemented

### Math Functions

Operator|Net.Http.WebApi.OData 4.x
--- | ---
round | implemented
floor | implemented
ceiling | implemented

### Type Functions

Operator|Net.Http.WebApi.OData 4.x
--- | ---
IsOf | implemented
Cast | implemented

## $format

Operator|Net.Http.WebApi.OData 4.x
--- | ---
`$format=atom` | implemented
`$format=json` | implemented
`$format=xml` | implemented
`$format=application/...` | implemented

## $orderby

Operator|Net.Http.WebApi.OData 4.x
--- | ---
asc `$orderby=Name asc` | implemented
desc `$orderby=Name desc` | implemented

## $select

Operator|Net.Http.WebApi.OData 4.x
--- | ---
wildcard `$select=*` | implemented
properties `$select=Name, DateOfBirth` | implemented
nested properties `$select=Address.Postcode` | not implemented

## $skip

Operator|Net.Http.WebApi.OData 4.x
--- | ---
`$skip=10` | implemented

## $top

Operator|Net.Http.WebApi.OData 4.x
--- | ---
`$top=5` | implemented

## Entity Key

URI Path|Net.Http.WebApi.OData 4.x
--- | ---
`/Products(1)` | not implemented (yet)

## Single Property

URI Path|Net.Http.WebApi.OData 4.x
--- | ---
`/Products(1)/Name` | not implemented (yet)

## $count (collection)

URI Path|Net.Http.WebApi.OData 4.x
--- | ---
`/Products/$count` | not implemented (yet)
`/Products/$count gt 0` | not implemented

## $links

URI Path|Net.Http.WebApi.OData 4.x
--- | ---
`/Products(0)/$links/Orders` | not implemented

## $value

URI Path|Net.Http.WebApi.OData 4.x
--- | ---
`/Products(1)/Name/$value` | not implemented (yet)