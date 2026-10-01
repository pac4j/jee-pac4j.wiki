### -> 8.0.4

CDI injection of `WebContext`, `SessionStore` and `ProfileManager` now works outside JSF using
`HttpServletResponseFilter`. Annotation scanning registers this filter automatically when the library
is in `WEB-INF/lib`. If scanning is disabled, register it before components that inject the response
or a pac4j web context. See [CDI outside JSF](https://github.com/pac4j/jee-pac4j/wiki/Get-the-authenticated-user-profiles#3-cdi-outside-jsf-804).
The existing FacesContext fallback remains available to JSF applications.

`FilterHelper` now enables asynchronous operations when `DispatcherType.ASYNC` is supplied.
An explicit Boolean parameter overrides this default. Request-only mappings remain synchronous
unless explicitly enabled. See [asynchronous requests](https://github.com/pac4j/jee-pac4j/wiki/Apply-security#6-asynchronous-requests-804).

CDI-produced profile managers now receive the `Config`, allowing expired profiles to be renewed.
Applications building the library with Java 23+ benefit from explicit Lombok annotation processing;
applications consuming the published JAR need no additional compiler configuration.

### -> 8.x

Version 6.x of pac4j and JDK 17 are now required.

### -> 7.x

The `pac4j-javaee` / `pac4j-jakartaee` artifact is pulled instead of the `pac4j-jee` artifact: JEE components are now in the `org.pac4j.jee` package.

### -> 6.1

The `pac4j-jee` artifact is pulled instead of the `pac4j-core` artifact.

### -> 6.0

Version 5.x of pac4j is now required. JDK 11 is required too.

The `multiProfile` and `saveInSession` options are now removed from the filters and handled at the `Client` level.

The `setConfigOnly`/`getConfigOnly` methods are renamed as `setConfig`/`getConfig`.

### -> 5.0

Version 4.x of pac4j is now required.

The `setConfig` and `getConfig` methods are now named `setSharedConfig` and `getSharedConfig`.

### 2.0 -> 3.0

The `FilterHelper` can be used to programmatically define filters and mappings, using an injected `Config`.

The `WebContext` and the `ProfileManager` are automatically produced by the `Pac4jProducer` and the `HttpServletResponseProducer` (based on JSF) and can be injected wherever they are needed.

### 1.3 - > 2.0

The `ApplicationLogoutFilter` has been renamed as `LogoutFilter` and now handles both the application and identity provider logouts.

### 1.2 - > 1.3

The `RequiresAuthenticationFilter` is now named `SecurityFilter` with the `clients`, `authorizers` and `matchers` parameters instead of the previous `clientName`, `authorizerName` and `matcherName`.

The `ApplicationLogoutFilter` behaviour has slightly changed: even without any `url` request parameter, the user will be redirected to the `defaultUrl` if it has been defined.

### 1.1 -> 1.2

Authorizations are now handled by the library so the `ClientFactory` can now longer be used and is replaced by a `ConfigFactory` which builds a `Config` which gathers clients (for authentication) and authorizers (for authorizations).

The `isAjax` parameter is no longer available as AJAX requests are now automatically detected. The `stateless` parameter is no longer available as the stateless nature is held by the client itself.

The `requireAnyRole` and `requieAllRoles` parameters are no longer available and authorizers must be used instead (with the `authorizerName` parameter).

The application logout process can be managed with the `ApplicationLogoutFilter`.
