### response:NewFile(filepath)
Returns a file and sets an appropriate `Content-Type` header. Filepath is bound to rules set by love.filesystem.read
  * **filepath: string**
  * **return: string**

***

### response:NewJson(t)
Encodes a table as JSON string and sets an appropriate `Content-Type` header
  * **t: table**
  * **return: string**

***

### response:NewPage(filepath)
Returns an HTML page and sets an appropriate `Content-Type` header. Filepath is bound to rules set by love.filesystem.read. Currently doesn't have any substantial differences to response:NewFile except for locked header type
  * **filepath: string**
  * **return: string**

***

### response:SetHeader(key, value)
Sets a response header
  * **key: string**
  * **value: string**

***

### response:GetHeaders()
Returns the table with response headers
  * **return: table**

***

### response:SetCode(code)
Sets the HTTP response code
  * **code: integer**

***

Returns the HTTP response code
### response:GetCode()
  * **return: integer**