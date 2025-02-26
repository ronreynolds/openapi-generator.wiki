(as of 2025-02-26)
## invoker-package
### ApiClient extends JavaTimeFormatter
* fields
    * <ins>-bodyMethods: List<String> = Arrays.asList("POST", "PUT", "DELETE", "PATCH")</ins> (should be Set; technically ALL methods can have bodies?)
    * -defaultHeaderMap: Map< String, String>
    * -defaultCookieMap: Map< String, String>
    * -basePath: String
    * #servers: List< ServerConfiguration> (why are these protected?)
    * #serverIndex: Integer
    * #serverVariables: Map< String,String>
    * -debugging: boolean (removes need for request/response interceptors just for logging HTTP traffic?)
    * -connectionTimeout: int (assuming millis?)
    * -httpClient: CloseableHttpClient
    * -objectMapper: ObjectMapper
    * #tempFolderPath: String
    * -authentications: Map< String, Authentication>
    * -lastStatusCodeByThread: Map< Long, Integer> (this is a hand-made ThreadLocal; will leak as threads die)
    * -lastResponseHeadersByThread: Map< Long, Map< String, List< String>>> (this is a hand-made ThreadLocal; will leak as threads die)
    * -dateFormat: DateFormat (different from what's inherited from JavaTimeFormatter?)
* methods
    * <ins>+buildDefaultDateFormat(): DateFormat</ins> (why?)
    * +ApiClient()
    * +ApiClient(CloesableHttpClient)
    * +getObjectMapper(): ObjectMapper
    * +setObjectMapper(ObjectMapper): ApiClient
    * +getHttpClient(): CloseableHttpClient
    * +setHttpClient(CloseableHttpClient): ApiClient
    * +getBasePath(): String
    * +setBasePath(String): ApiClient
    * +getServers(): List< ServerConfiguration>
    * +setServers(List< ServerConfiguration>): ApiClient 
    * +setServerIndex(Integer): ApiClient (why not int?  apparently setting to null causes fallback to basePath)
    * +getServerVariables(): Map< String, String>
    * +setServerVariables(Map< String, String>): ApiClient
    * +getStatusCode(): int (deprecated; no replacement specified) (uses hand-made ThreadLocal map)
    * +getResponseHeaders(): Map< String, List< String>> (deprecated; no replacement specified) (uses hand-made ThreadLocal map)
    * +getAuthentications(): Map< String, Authentication>
    * +getAuthentication(String): Authentication
    * if `hasHttpBearerMethods`
      * +setBearerToken(String): ApiClient
      * +setBearerToken(Supplier< String>): void (odd that it doesn't also return ApiClient)
    * if `hasHttpBasicMethods`
      * +setUsername(String): ApiClient
      * +setPassword(String): ApiClient
    * if `hasApiKeyMethods`
      * +setApiKey(String): ApiClient
      * +setApiKeyPrefix(String): ApiClient
    * if `hasOAuthMethods`
      * +setAccessToken(String): ApiClient
    * +getTempFolderPath(): String
    * +setTempFolderPath(String): ApiClient
    * +addDefaultHeader(String, String): ApiClient
    * +addDefaultCookie(String, String): ApiClient
    * +isDebugging(): boolean
    * +setDebugging(boolean): ApiClient
    * +getConnectTimeout(): int (millis) 
    * +setConnectTimeout(int): ApiClient
    * +getDateFormat(): DateFormat
    * +setDateFormat(DateFormat): ApiClient
    * +parseDate(String): Date
    * +formatDate(Date): String
    * +parameterToString(Object): String (VERY similar to java-native's ApiClient.valueToString but with a few more types)
    * +parameterToPair(String, Object): List< Pair>
    * +parameterToPairs(String, String, Collection< ?>): List< Pair>
    * +isJsonMime(String): boolean
    * +selectHeaderAccept(String[]): String
    * +selectHeaderContentType(String[]): String
    * +escapeString(String): String (just like java-native's ApiClient.urlEncode; just not static)
    * +serialize(Object, Map< String, Object>, ContentType): HttpEntity
    * +deserialize(CloseableHttpResponse, TypeReference< T>): T
    * +getBaseURL(): String (serverIndex validation should be moved to setServerIndex; and/or just set baseURL there)
    * +invokeAPI(String, String, List< Pair>, List< Pair>, String, Object, Map< String, String>, Map< String, String>, Map< String, Object>, String, String, String[], TypeReference< T>): T (**wow!!**)
    * #transformResponseHeaders(Header[]): Map< String, List< String>> (why protected?)
    * #prepareDownloadFile(String): File
    * #isSuccessfulStatus(int): boolean
    * #isBodyAllowed(String): boolean
    * #buildCookie(String, String, URI): Cookie
    * #processResponse(CloseableHttpResponse, TypeReference<T>): T
    * -getContentType(String): ContentType
    * -getResponseMimeType(HttpResponse): String
    * -downloadFileFromResponse(CloseableHttpResponse): File
    * -buildUrl(String, List< Pair>, List< Pair>, String): String
    * -updateParamsForAuth(String[], List< Pair>, Map< String, String>, Map< String, String>): void

### ApiException extends Exception (too many ctors; could use a builder) (same as java-native)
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

### BaseApi (abstract; extended by all *Api classes)
* fields
    * #apiClient: ApiClient
* methods
    * +BaseApi()
    * +BaseApi(ApiClient)
    * +getApiClient(): ApiClient
    * +setApiClient(ApiClient): void
    * +invokeAPI(String, String): void
    * +invokeAPI(String, String, Map< String,String>): void
    * +invokeAPI(String, String, Object): void
    * +invokeAPI(String, String, Object, Map< String,String>): void
    * +invokeAPI(String, String, TypeReference< T>): T
    * +invokeAPI(String, String, Object, TypeReference< T>): T
    * +invokeAPI(String, String, Object, TypeReference< T>, Map< String,String>): T

### Configuration (same as java-native)
* fields
    * <ins>+VERSION: String = "2.0.0"</ins> (final)
    * <ins>-defaultApiClient: ApiClient = new ApiClient</ins>
* methods
    * <ins>+getDefaultApiClient(): ApiClient</ins>
    * <ins>+setDefaultApiClient(ApiClient): void</ins>

### JavaTimeFormatter (not in google-style)
* fields
  * -offsetDateTimeFormatter: DateTimeFormatter = DateTimeFormatter.ISO_OFFSET_DATE_TIME ("2011-12-03T10:15:30+01:00")
* methods
  * +getOffsetDateTimeFormatter(): DateTimeFormatter
  * +setOffsetDateTimeFormatter(DateTimeFormatter): void
  * +parseOffsetDateTime(String): OffsetDateTime
  * +formatOffsetDateTime(OffsetDateTime): String

### Pair (not in google-style) (same as java-native)
* fields
    * -name: String = "" (could be final; only ctor calls set)[https://github.com/OpenAPITools/openapi-generator/pull/20743]
    * -value: String = "" (could be final; only ctor calls set)
* methods
    * +Pair(String, String)
    * +getName(): String
    * +getValue(): String
    * -setName(String): void
    * -setValue(String): void
    * -isValidString(String): boolean

### RFC3339DateFormat extends DateFormat (same as java-native)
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

### ServerConfiguration (not in google-style) (same as java-native)
* fields (all public non-final!)
    * +URL: String
    * +description: String
    * +variables: Map< String, ServerVariable>
* methods
    * +ServerConfiguration(String, String, Map< String, ServerVariable>)
    * +URL(Map< String,String>): String
    * +URL(): String

### ServerVariable (not in google-style) (same as java-native)
* fields (all public non-final!)
    * +description: String
    * +defaultValue: String
    * +enumValues: HashSet< String> = null
* methods
    * +ServerVariable(String, String, HashSet< String>)

### StringUtil
* fields
  * **none** 
* methods
  * <ins>+containsIgnoreCase(String[], String): boolean</ins>  
  * <ins>+join(String[], String): String</ins>
  * <ins>+join(Collection< String>, String): String</ins>

## api-package
### *Domain*Api extends BaseApi
* fields
    * *none*
* methods
    * *Domain*Api()
    * *Domain*Api(ApiClient)
    * +invokeAPI(String, String, Object, TypeReference< T>, Map< String, String>): T
    * +*operation*(*operation-input*): Response-Type
    * +*operation*(*operation-input*, additionalHeaders: Map< String,String>): Response-Type

## auth-package (nothing here should be library-specific)
### ApiKeyAuth implements Authentication
* fields
    * -location: String (final) 
    * -paramName: String (final)
    * -apiKey: String
    * -apiKeyPrefix: String
* methods
    * +ApiKeyAuth(String, String)
    * +getLocation(): String
    * +getParamName(): String
    * +getApiKey(): String
    * +setApiKey(String): void
    * +getApiKeyPrefix(): String
    * +setApiKeyPrefix(String): void
    * +applyToParams(queryParams: List< Pair>, headerParams: Map< String,String>, cookieParams: Map< String,String>): void

### Authentication (interface)
* fields
  * *none*
* methods
    * +applyToParams(queryParams: List< Pair>, headerParams: Map< String,String>, cookieParams: Map< String,String>): void

### HttpBasicAuth
* fields
    * -username: String
    * -password: String
* methods
    * +getUsername(): String
    * +setUsername(String): void
    * +getPassword(): String
    * +setPassword(String): void
    * +applyToParams(queryParams: List< Pair>, headerParams: Map< String,String>, cookieParams: Map< String,String>): void

### HttpBearerAuth
* fields
    * -scheme: String (final) (e.g., "Bearer"; why does this even support different schemes?  "Bearer" is in the class name)
    * -tokenSupplier: Supplier< String>
* methods
    * <ins>-upperCaseBearer(String): String</ins> (called every time in applyToParams; should be moved to ctor)[https://github.com/OpenAPITools/openapi-generator/pull/20743]
    * +HttpBearerAuth(String scheme)
    * +getBearerToken(): String
    * +setBearerToken(String): void
    * +setBearerToken(Supplier< String>): void
    * +applyToParams(queryParams: List< Pair>, headerParams: Map< String,String>, cookieParams: Map< String,String>): void
  
### OAuth implements Authentication
* fields
    * -accessToken: String
* methods
  * +getAccessToken(): String
  * +setAccessToken(String): void
  * +applyToParams(queryParams: List< Pair>, headerParams: Map< String,String>, cookieParams: Map< String,String>): void

### OAuthFlow (enum) ("OAuth flows that are supported by this client")
* fields (all final)
  * <ins>ACCESS_CODE</ins>
  * <ins>IMPLICIT</ins>
  * <ins>PASSWORD</ins>
  * <ins>APPLICATION</ins>
* methods
  * *none*

## model-package
### *Model-Type* (VERY much like java-native version except in `toUrlQueryString(String)`)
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
        * uses `URLEncoder.encode(String.valueOf(...), "UTF-8").replaceAll("\\+", "%20")` is used directly` rather than `ApiClient.valueToString()` (should be moved to URL-util or at minimum use `StandardCharsets.UTF_8` and avoid all those try-catchs)

