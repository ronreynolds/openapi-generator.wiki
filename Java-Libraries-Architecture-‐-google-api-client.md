(as of 2025-02-26)
## invoker-package
### ApiClient
* fields
  * <ins>-defaultBasePath: String</ins> (final) 
  * -basePath: String (final)
  * -objectMapper: ObjectMapper (final)
  * -httpRequestFactory: com.google.api.client.http.HttpRequestFactory (final)
* methods
  * <ins>-createDefaultObjectMapper(): ObjectMapper</ins>
  * +ApiClient()
  * +ApiClient(String, HttpTransport, HttpRequestInitializer, ObjectMapper)
  * +getBasePath(): String
  * +getObjectMapper(): ObjectMapper
  * +getHttpRequestFactory(): HttpRequestFactory
  * for-each *Domain*
    * +*Domain*Api(): *Domain*Api (factory method to create *Domain*Api object with `this` ApiClient) (why?  fewer imports? IoC-fun?)
    
#### ApiClient.JacksonJsonHttpContent extends AbstractHttpContent
* fields
  * -data: Object (final)
* methods
  * +JacksonJsonHttpContent(Object)
  * +writeTo(OutputStream): void (`ApiClient.objectMapper.writeValue(out, data)`)

### RFC3339DateFormat extends DateFormat (common)
* fields
    * <ins>-serialVersionUID: long = 1</ins> (final) (because ancestor class is Serializable)
    * <ins>-TIMEZONE_Z: TimeZone = TimeZone.getTimeZone("UTC")</ins> (final)
    * -fmt: StdDateFormat (final)
* methods
    * +RFC3339DateFormat()
    * +parse(String): Date
    * +parse(String, ParsePosition): Date
    * +format(Date, StringBuffer, FieldPosition): StringBuffer
    * +clone(): Object (because ancestor class is Cloneable)

### ServerConfiguration (common)
* fields (all public non-final!)
    * +URL: String
    * +description: String
    * +variables: Map< String, ServerVariable>
* methods
    * +ServerConfiguration(String, String, Map< String, ServerVariable>)
    * +URL(Map< String,String>): String
    * +URL(): String

### ServerVariable (common)
* fields (all public non-final!)
    * +description: String
    * +defaultValue: String
    * +enumValues: HashSet< String> = null
* methods
    * +ServerVariable(String, String, HashSet< String>)

### StringUtil (common)
* fields
    * **none**
* methods
    * <ins>+containsIgnoreCase(String[], String): boolean</ins>
    * <ins>+join(String[], String): String</ins>
    * <ins>+join(Collection< String>, String): String</ins>


## api-package
### *Domain*Api
* fields
  * -apiClient: ApiClient
* methods
  * +*Domain*Api()
  * +*Domain*Api(ApiClient)
  * +getApiClient(): ApiClient
  * +setApiClient(ApiClient): void
  * for-each *operation*
    * +*operation*(*operation-input*): *Operation-Response-Type*
    * +*operation*(*operation-input*, params: Map< String, Object>): *Operation-Response-Type*
    * +*operation*ForHttpResponse(*operation-input*): HttpResponse
    * +*operation*ForHttpResponse(*operation-input*, params: Map< String, Object>): HttpResponse


## model-package
### *Model-Type* (common)
* fields
  * for-each *field*
    * -*field-name*: *Field-Type*
* methods
  * +*Model-Type*()
  * for-each *field*
    * +*field-name*(*Field-Type*): *Model-Type* (for fluent set chaining)
    * if *Field-Type* is collection
      * +add*Field-name*(*Field-Type*): *Model-Type* (for fluent set chaining)
    * +get*Field-name*(): *Field-Type*
    * +set*Field-name*(*Field-Type*): void
  * +equals(Object): boolean
  * +hashCode(): int
  * +toString(): String
  * -toIndentedString(Object): String (could be a shared static utility method)