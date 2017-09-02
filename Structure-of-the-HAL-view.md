Just like regular GSON view the HAL view includes the model and the definition of the resulting document. The model is exactly the same as in regular GSON view.

The definition of the HAL document start with keyword "`hal`" follow by some optional parameters and closure.

## Parameters for the top level "`hal`" element

|parameter|default value|description|
|:-------:|:------------|:----------|
|URL      |URL mapped to the Controller|Can be any value described in ... including empty string
|queryParams| -- |The query part of the URL
|values| -- |The values to include into the resulting document on the top level

