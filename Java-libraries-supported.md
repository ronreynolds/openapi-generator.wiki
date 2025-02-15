the openapi-generator project currently (2025-02-15) supports the use of 15 different HTTP-handling libraries, some that require a specific JSON-processing library and some that don't.  the purpose of this wiki is to document them and to start to plan a way to make them more consistent with each other.  all of this is based on the code (mustache files and generated sample java) and not the published docs.

# The libraries
based on:
* `modules/openapi-generator/src/main/resources/Java/libraries` 
* `org.openapitools.codegen.languages.AbstractJavaCodegen`
* `org.openapitools.codegen.languages.JavaClientCodegen`

| HTTP library | JSON library options | Specific behaviors/features |
| --- | --- | --- |
| [apache-httpclient](https://hc.apache.org/httpcomponents-client-4.5.x/index.html) | Jackson | ... |
| [feign](https://github.com/OpenFeign/feign) | GSON or Jackson | ... |
| [google-api-client](https://developers.google.com/api-client-library/java) | Jackson | ... |
| [jersey2](https://jersey.github.io/) | Jackson | ... |
| [jersey3](https://jersey.github.io/) | Jackson | ... |
| [microprofile](https://microprofile.io/) | GSON(maybe) or Jackson | ... |
| [native](https://openjdk.org/groups/net/httpclient/intro.html) | GSON or Jackson (tho only Jackson is listed in pom) | ... |
| [okhttp-gson](https://square.github.io/okhttp/) | GSON | ... |
| [rest-assured](https://rest-assured.io/) | GSON or Jackson | ... |
| [restclient](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html) | Jackson | ... |
| [resteasy](https://resteasy.dev/) | Jackson | ... |
| [resttemplate](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/client/RestTemplate.html) | GSON or Jackson | ... |
| [retrofit2](https://square.github.io/retrofit/) | GSON or Jackson | play24/25/26 seem to dictate Jackson |
| [vertx](https://vertx.io/) | Jackson | ... |
| [webclient](https://docs.spring.io/spring-framework/reference/web/webflux-webclient.html) | Jackson | ... |