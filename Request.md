### request:GetJson()
Returns the query as a JSON converted table
    * **return: table**

***

### request:GetHeaders()
Returns the table with request headers
    * **return: table**

***

### request:GetRaw()
Returns raw text query 
    * **return: string**

***

### request:GetUrlEncoded(key)
Returns the query arguments encoded in URL after `?`. If key is provided then returns the value, otherwise it returns the whole table
    * **key: string** _(optional)_
    * **return: string|table** 

***

### request:GetUrlArgs(key)
Returns the query arguments defined in :Route() with <>. If key is provided returns the value, otherwise it returns the whole table
    * **key: string** _(optional)_
    * **return string|table**