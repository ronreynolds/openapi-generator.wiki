# invoker-package
## ApiClient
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

## ApiException
## ApiResponse
## Configuration
## JSON
## Pair
## RFC3339DateFormat
## ServerConfiguration
## ServerVariable

# api-package
## *Domain*Api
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

# model-package
## AbstractOpenApiSchema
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

## *Model-Type*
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
