Just like regular GSON view the HAL view includes the model and the definition of the resulting document. The model is exactly the same as in regular GSON view.

The definition of the HAL document start with keyword "`hal`" follow by some optional parameters and closure.

## Parameters for the top level "`hal`" element

The top level "`hal`" element may have no parameters, single URL parameter, single values parameter, URL and values parameters or all 3 as listed below.

|parameter|default value|description|
|:-------:|:------------|:----------|
|URL      |URL mapped to the Controller|Can be any value described in [page](https://github.com/C06A/HALM/wiki/Different-forms-of-URLs) including empty string
|queryParams| -- |The query part of the URL
|values     | -- |The values to include into the resulting document on the top level

## Closure for the top level "`hal`" element

The closure may include any combination of follow:

* [curie](https://github.com/C06A/HALM/wiki/Links-and-Templates)
* [link](https://github.com/C06A/HALM/wiki/Links-and-Templates)
* [template](https://github.com/C06A/HALM/wiki/Links-and-Templates)
* [embedded](https://github.com/C06A/HALM/wiki/Embedded)
* [values](https://github.com/C06A/HALM/wiki/Values)

Each element includes the name. All elements of the same kind with the same name are combined into collection of that type with that name.