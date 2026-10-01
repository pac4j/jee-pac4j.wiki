### 1) Using the `HttpServletRequest`

*pac4j* takes care of populating the `HttpServletRequest` with security information.
In particular it is possible to retrieve a `Principal` via `getUserPrincipal()` (or simply its name, i.e., username or id, via `getRemoteUser()`) and check the user's roles via `isUserInRole()`.

### 2) Using the `ProfileManager`

Alternatively, you can get the profile of the authenticated user using the `ProfileManager` (or `SpringSecurity(Reactive)ProfileManager` in a Spring Security (reactive) webapp or `ShiroProfileManager` in a Shiro webapp).

**>> Read the [documentation](https://www.pac4j.org/docs/profile-manager.html) of the `ProfileManager` component**.

Here, `config` is the application's pac4j configuration and `request` / `response` are the current HTTP servlet objects. `JEEContext`, `JEEFrameworkParameters` and `JEESessionStoreFactory` are in the `org.pac4j.jee.context` and `org.pac4j.jee.context.session` packages.

Example:

```java
WebContext context = new JEEContext(request, response);
SessionStore sessionStore = JEESessionStoreFactory.INSTANCE.newSessionStore(new JEEFrameworkParameters(request, response));
ProfileManager manager = new ProfileManager(context, sessionStore);
manager.setConfig(config);
Optional<UserProfile> profile = manager.getProfile();
```

or using CDI (JEE):

```java
@Named
@RequestScoped
public class ProfileView {

    @Inject
    private WebContext webContext;

    @Inject
    private SessionStore sessionStore;

    @Inject
    private ProfileManager profileManager;

    public Object getProfile() {
        return profileManager.getProfile().orElse(null);
    }
}
```

### 3) CDI outside JSF (8.0.4+)

`HttpServletResponseFilter` makes the current response available to `HttpServletResponseProducer`,
so the CDI example above also works in servlet and REST requests. A unique CDI `Config` bean must
be available. Inject pac4j components into request-scoped beans so they belong to the current request.
CDI-produced profile managers receive this configuration for renewal of expired profiles.

The filter is discovered through `@WebFilter` when the library is in `WEB-INF/lib` and annotation
scanning is enabled. Existing JSF applications can still use the FacesContext fallback.

If scanning is disabled, for example with `metadata-complete="true"`, register the filter explicitly
before filters or servlets which inject the response or a pac4j web context:

```xml
<filter>
  <filter-name>pac4jHttpServletResponseFilter</filter-name>
  <filter-class>org.pac4j.jee.filter.HttpServletResponseFilter</filter-class>
  <async-supported>true</async-supported>
</filter>
<filter-mapping>
  <filter-name>pac4jHttpServletResponseFilter</filter-name>
  <url-pattern>/*</url-pattern>
  <dispatcher>REQUEST</dispatcher>
  <dispatcher>FORWARD</dispatcher>
  <dispatcher>INCLUDE</dispatcher>
  <dispatcher>ERROR</dispatcher>
  <dispatcher>ASYNC</dispatcher>
</filter-mapping>
```

Or register it during servlet context initialization using `FilterHelper`:

```java
filterHelper.addFilterMapping("pac4jHttpServletResponseFilter", new HttpServletResponseFilter(),
    true, "/*", DispatcherType.REQUEST, DispatcherType.FORWARD, DispatcherType.INCLUDE,
    DispatcherType.ERROR, DispatcherType.ASYNC);
```

Use `jakarta.servlet.DispatcherType` with `jakartaee-pac4j`, or `javax.servlet.DispatcherType` with
`javaee-pac4j`. The filter restores the outer response after nested dispatches and retains it while
asynchronous processing is active. All filters and the servlet in an asynchronous request chain
must support asynchronous operations.
