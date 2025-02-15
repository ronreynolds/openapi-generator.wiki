the `JavaClientCodegen` class of the openapi-generator project currently (2025-02-15) supports the use of 15 different HTTP-handling libraries, some that require a specific JSON-processing library and some that don't.  a few other Java client libraries are supported by entirely different `Codegen` classes (JavaCXFClient, JavaHelidonClient, JavaHelidonCommon, ~~JavaMicronaut~~ (now deprecated), etc) which are beyond the scope of this wiki for now. 

the purpose of this wiki is to document the basics of the libraries supported by `JavaClientCodegen` and to start to plan a way to make them more consistent with each other.  all of this is based on the code (mustache files and generated sample java) and not the published docs.  the number of mustache files for a specific library seems a reasonable start for a complexity metric.

# The libraries
based on:
* `modules/openapi-generator/src/main/resources/Java/libraries` 
* `org.openapitools.codegen.languages.AbstractJavaCodegen`
* `org.openapitools.codegen.languages.JavaClientCodegen`

| HTTP library | JSON library options | Notes |
| --- | --- | --- |
| [apache-httpclient](https://hc.apache.org/httpcomponents-client-4.5.x/index.html) | Jackson | 7 mustaches; `ApiClient extends JavaTimeFormatter` |
| [feign](https://github.com/OpenFeign/feign) | GSON or Jackson | 14 mustaches + auth and model dir; no `JavaTimeFormatter` |
| [google-api-client](https://developers.google.com/api-client-library/java) | Jackson | 6 mustaches; no `JavaTimeFormatter` |
| [jersey2](https://jersey.github.io/) | Jackson | 20 mustaches + auth dir; `ApiClient extends JavaTimeFormatter` |
| [jersey3](https://jersey.github.io/) | Jackson | 21 mustaches + auth dir; `ApiClient extends JavaTimeFormatter` |
| [microprofile](https://microprofile.io/) | Jackson or JSON-B | 35 mustaches; no `ApiClient` at all |
| [native](https://openjdk.org/groups/net/httpclient/intro.html) | GSON or Jackson (tho only Jackson is listed in pom) | Java-11+; 23 mustaches; no `JavaTimeFormatter` |
| [okhttp-gson](https://square.github.io/okhttp/) | GSON | 24 mustaches + auth dir; no `JavaTimeFormatter` |
| [rest-assured](https://rest-assured.io/) | GSON or Jackson | Java-8 only; 12 mustaches; no `JavaTimeFormatter` |
| [restclient](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html) | Jackson | 6 mustaches + auth dir; `ApiClient extends JavaTimeFormatter` |
| [resteasy](https://resteasy.dev/) | Jackson | 6 mustaches; `ApiClient extends JavaTimeFormatter` |
| [resttemplate](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/client/RestTemplate.html) | Jackson | 9 mustaches; `ApiClient extends JavaTimeFormatter` |
| [retrofit2](https://square.github.io/retrofit/) | GSON or Jackson (play24/25/26 seem to dictate Jackson) | 15 mustaches + auth, play24, play25, play26, play-common.auth dir; no `JavaTimeFormatter`|
| [vertx](https://vertx.io/) | Jackson | 9 mustaches + auth dir; `ApiClient extends JavaTimeFormatter` |
| [webclient](https://docs.spring.io/spring-framework/reference/web/webflux-webclient.html) | Jackson | 8 mustaches + auth dir; `ApiClient extends JavaTimeFormatter` |