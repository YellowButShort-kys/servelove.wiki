### server:Route(route, func, methods, authentication)
Creates a new resource on the server. 
If a path contains <>, then any alphanumeric combination can be a part of the path. For example path `/users/<user_id>/<page>` will be accessible at `/users/ab123/about_me`. `ab123` and `about_me` can be accessed by request:GetUrlArgs("user_id") and request:GetUrlArgs("page") respectively.
  * **route: string** Address of the resource. Must start with "/". Path can include <>.
  * **func: function** Callback that will be called when the address is requested. The function takes ServeLoveRequest and ServeLoveResponse as arguments. Whatever the function returns will be sent as a response body
  * **methods: table** _(optional)_ What methods will the server accept. If not provided, all methods are allowed  
  * **authentication: function** _(optional)_ Callback that will be called when the address is requested prior to the regular callback. Used to authenticate the user. Must return either true or false. If the result is true - callback is called and everything goes as usual. If the result is false - the server sends 403 Forbidden 

***

### server:RouteFolder(path, methods, prefix, authentication)
Similar to server:Route, but opens an entire folder for access. Can be used for stuff like assets.
  * **path: string** Path to the folder relative to where the library was required
  * **methods: table** _(optional)_ What methods will the server accept. If not provided, all methods are allowed
  * **prefix: string** _(optional)_ What should come before the path in the URL. For example "/assets/".
  * **authentication: function** _(optional)_ Callback that will be called when the address is requested prior to the regular callback. Used to authenticate the user. Must return either true or false. If the result is true - callback is called and everything goes as usual. If the result is false - the server sends 403 Forbidden 

***

### server:Run(retries, retry_timeout)
Starts the server. If any of the SSL related functions are used, it the server will run using HTTPS, otherwise, it will use HTTP. NOTE: this function is thread locking! Run the server in a thread if you want to avoid it
  * **retries: number** _(optional)_ If the launch is failed (for example due to busy port), this many retries will the server take before surrendering. -1 for infinity
  * **retry_timeout: number** _(optional)_ If the launch has failed (for example due to busy port), this is the time in-between the attempts

***

### server:Verbose(level)
Sets the verbosity level
  * **level: "NONE"|"ERROR"|"WARN"|"INFO"|"DEBUG"** Default is "INFO"

***

### server:StartProfiler()
Starts the profiler to measure the performance of your code

***

### server:DisableProfiler()
Stops the recording of the profiler

***

### server:PrintProfiler(minimum)
Outputs the profiler results into console and returns it as a string
  * **minimum: integer** Any paths with less entries than this numbers will be ignored during printing. Useful to avoid cluttering
  * **returns: string**

***

### server:GetStatusResponses()
Returns default StatusResponses. Can be used for setting default page, or to modify existing error page.
  * **returns: table**

***

Note: all these files should be provided by the service you used to get an SSL certification. Generally speaking, you need only PrivateKey and Certificate to work. Using any of these functions will automatically enable (and force) SSL
### server:PrivateKey(filepath)
Sets the SSL Private Key (absolute path). 
### server:Certificate(filepath)
Sets the SSL Certificate (absolute path)
### server:CaFile(filepath)
Sets the SSL CA File (absolute path)