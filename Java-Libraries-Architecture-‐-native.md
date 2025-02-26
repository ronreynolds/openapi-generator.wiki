(as of 2025-02-26)
## invoker-package
### ApiClient
* fields
    * -builder: HttpClient.Builder
    * -mapper: ObjectMapper
    * -scheme: String
    * -host: String
    * -port: int
    * -basePath: String
    * -interceptor: Consumer< HttpRequest.Builder>
    * -responseInterceptor: Consumer< HttpResponse< InputStream>>
    * -asyncResponseInterceptor: Consumer< HttpResponse< String>>
    * -readTimeout: Duration
    * -connectTimeout: Duration
* methods
    * <ins>+valueToString(Object): String</ins> (deprecate and move to String util class)
    * <ins>+urlEncode(String): String</ins> (deprecate and move to HTTP util class)
    * <ins>+parameterToPairs(String, Object): List< Pair></ins> (deprecate and move to Pair class)
    * <ins>+parameterToPairs(String, String, Collection< ?>): List< Pair></ins> (deprecate and move to Pair class)
    * <ins>+createDefaultObjectMapper(): ObjectMapper</ins> (deprecate and move to JSON class)
    * <ins>+createDefaultHttpClientBuilder(): HttpClient.Builder</ins> (could be in a HTTP util class instead)
    * +ApiClient()
    * +ApiClient(HttpClient.Builder, ObjectMapper, String)
    * -getDefaultBaseUri(): String
    * +updateBaseUri(String): void
    * +setHttpClientBuilder(HttpClient.Builder): ApiClient
    * +getHttpClient(): HttpClient
    * +setObjectMapper(ObjectMapper): ApiClient
    * +getObjectMapper(): ObjectMapper
    * +setHost(String host): ApiClient
    * +setPort(int port): ApiClient
    * +setBasePath(String): ApiClient
    * +getBaseUri(): String
    * +setScheme(String): ApiClient
    * +setRequestInterceptor(Consumer< HttpRequest.Builder>): ApiClient
    * +getRequestInterceptor(): Consumer< HttpRequest.Builder>
    * +setResponseInterceptor(Consumer< HttpResponse< InputStream>>): ApiClient
    * +getResponseInterceptor(): Consumer< HttpResponse< InputStream>>
    * +setAsyncResponseInterceptor(Consumer< HttpResponse< String>>): ApiClient
    * +getAsyncResponseInterceptor(): Consumer< HttpResponse< String>>
    * +setReadTimeout(Duration): ApiClient
    * +getReadTimeout(): Duration
    * +setConnectTimeout(Duration): ApiClient
    * +getConnectTimeout(): Duration

### ApiException extends Exception (too many ctors; could use a builder)
* fields
    * <ins>-serialVersionUID: long = 1</ins> (ancestor is Serializable)
    * -code: int
    * -responseHeaders: HttpHeaders
    * -responseBody: String
* methods
    * +ApiException()
    * +ApiException(Throwable)
    * +ApiException(String)
    * +ApiException(String, Throwable, int, HttpHeaders, String)
    * +ApiException(String, int, HttpHeaders, String)
    * +ApiException(String, Throwable, int, HttpHeaders)
    * +ApiException(int, HttpHeaders, String)
    * +ApiException(int, String)
    * +ApiException(int, String, HttpHeaders, String)
    * +getCode(): int
    * +getResponseHeaders(): HttpHeaders
    * +getResponseBody(): String

### ApiResponse< T>
* fields (could all be final)
    * -statusCode: int
    * -headers: Map< String, List< String>>
    * -data: T
* methods
    * +ApiResponse(int, Map<String, List<String>>)
    * +ApiResponse(int, Map<String, List<String>>, T)
    * +getStatusCode(): int
    * +getHeaders(): Map< String, List< String>> (exposes mutable Map)
    * +getData(): T

### Configuration [pending enhancements](https://github.com/OpenAPITools/openapi-generator/pull/20738)
* fields
    * <ins>+VERSION: String = "2.0.0"</ins> (final)
    * <ins>-defaultApiClient: ApiClient = new ApiClient</ins>
* methods
    * <ins>+getDefaultApiClient(): ApiClient</ins>
    * <ins>+setDefaultApiClient(ApiClient): void</ins>

### JSON
* fields
    * <ins>-json: JSON = new JSON()</ins> (pseudo-singleton; non-final)
    * <ins>-modelDiscriminators: Map< Class< ?>, ClassDiscriminatorMapping></ins>
    * <ins>-modelDescendants: Map< Class< ?>, Map<String, Class<?>>></ins>
    * -mapper: ObjectMapper (could be final)
* methods
    * <ins>+registerDiscriminator(Class< ?>, String, Map< String, Class< ?>>): void</ins>
    * <ins>+registerDescendants(Class< ?>, Map< String, Class< ?>> descendants): void</ins>
    * <ins>+getDefault(): JSON</ins>
    * <ins>+setDefault(JSON): void</ins>
    * <ins>+getClassForElement(JsonNode, Class< ?>): Class< ?></ins>
    * <ins>+isInstanceOf(Class< ?>, Object, Set< Class< ?>>): boolean
    * +JSON()
    * +setDateFormat(DateFormat): void
    * +getMapper(): ObjectMapper

#### JSON.ClassDiscriminatorMapping (private static inner-class)
* fields
    * modelClass: Class< ?>
    * discriminatorName: String
    * discriminatorMappings: Map< String, Class< ?>>
* methods
    * ClassDiscriminatorMapping(Class< ?> cls, String propertyName, Map<String, Class< ?>> mappings)
    * getDiscriminatorPropertyName(): String
    * getDiscriminatorValue(JsonNode): String
    * getClassForElement(JsonNode, Set< Class< ?>>): Class< ?>

### Pair (not in google-style)
* fields
    * -name: String = "" (could be final; only ctor calls set)
    * -value: String = "" (could be final; only ctor calls set)
* methods
    * +Pair(String, String)
    * +getName(): String
    * +getValue(): String
    * -setName(String): void
    * -setValue(String): void
    * -isValidString(String): boolean

### RFC3339DateFormat extends DateFormat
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

### ServerConfiguration (not in google-style)
* fields (all public non-final!)
    * +URL: String
    * +description: String
    * +variables: Map< String, ServerVariable>
* methods
    * +ServerConfiguration(String, String, Map< String, ServerVariable>)
    * +URL(Map< String,String>): String
    * +URL(): String

### ServerVariable (not in google-style)
* fields (all public non-final!)
    * +description: String
    * +defaultValue: String
    * +enumValues: HashSet< String> = null
* methods
    * +ServerVariable(String, String, HashSet< String>)

## api-package
### *Domain*Api
* fields
    * -memberVarHttpClient: HttpClient (final)
    * -memberVarObjectMapper: ObjectMapper (final)
    * -memberVarBaseUri: String (final)
    * -memberVarInterceptor: Consumer< HttpRequest.Builder> (final)
    * -memberVarReadTimeout: Duration (final)
    * -memberVarResponseInterceptor: Consumer< HttpResponse< InputStream>> (final)
    * -memberVarAsyncResponseInterceptor: Consumer< HttpResponse< String>> (final)
* methods
    * *Domain*Api()
    * *Domain*Api(ApiClient)
        * extracts all field values from `ApiClient`
    * #getApiException(String, HttpResponse< InputStream>): ApiException (could be static if formatExceptionMessage is static)
    * #formatExceptionMessage(String, int, String): String (could be static)
    * +*operation*(*operation-input*): Response-Type
    * +*operation*WithHttpInfo(*operation-input*): ApiResponse< Response-Type>
    * -*operation*RequestBuilder(*operation-input*): HttpRequest.Builder

## model-package
### AbstractOpenApiSchema
* fields
    * -instance: Object
    * -isNullable: Boolean
    * -schemaType: String (final)
* methods
    * +AbstractOpenApiSchema(String, Boolean)
    * +getSchemas(): Map<String,Class<?>>
    * +getActualInstance(): Object
    * +setActualInstance(Object): void
    * +getActualInstanceRecursively(): Object
    * -getActualInstanceRecursively(AbstractOpenApiSchema): Object
    * +getSchemaType(): String
    * +toString(): String
    * -toIndentedString(Object): String
    * +equals(Object): boolean
    * +hashCode(): int
    * +isNullable(): Boolean (should return boolean)

### *Model-Type*
* fields
    * -field-name: Field-Type
* methods
    * +*Model-Type*()
    * +*field-name*get(): Field-Type
    * +*field-name*set(Field-Type): void
    * +*field-name*(Field-Type): _Type_ (for fluent set chaining)
    * +equals(Object): boolean
    * +hashCode(): int
    * +toString(): String
    * -toIndentedString(Object): String (could be static)
    * +toUrlQueryString(): String
    * +toUrlQueryString(prefix: String): String
        * uses `ApiClient.valueToString`
