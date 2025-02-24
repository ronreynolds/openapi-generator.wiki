* Configuration.apiClientFactory - Supplier<ApiClient> invoked when Configuration.getDefaultClient() is called and no value has yet been set
  * this provides a mechanism for code-gen using code to specify the settings of the default (typically only) ApiClient
  * this also provides a mechanism for using code to subclass ApiClient to extend its behavior (beyond just the pluggable request/response handlers)
* move static util methods out of ApiClient and into a static util class
* make generated library-specific code more consistent across libraries
  * in particular interested in java-native generated code
  * ApiClient varies by library; possibly we can find a "best" version and use that across all java libraries
  * much has been done by customizing via mustache files to avoid potentially impacting other libraries' generated code
  * unfortunately this means that every library generates a different framework; sometimes DRASTICALLY different, which makes it difficult for using-code to change libraries without impact
    * not inconceivable that someone would code to, say, java-native, and then want to switch to some other http library later
    * currently doing this could break a lot of code; tho perhaps i should try it first before assuming that... :thinking: 
      * i.e., is there REALLY value in making the various libraries' code consistent, at least at the interface level?