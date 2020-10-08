You need to define a callback endpoint via the `CallbackFilter` only for web applications (that is for `IndirectClient`).

**>> Read the [documentation](http://www.pac4j.org/docs/callback-endpoint.html) to understand its behavior and the available options.**

The default components are: `JEESessionStore.INSTANCE`, `JEEHttpActionAdapter.INSTANCE`, `DefaultCallbackLogic.INSTANCE` and `JEEContextFactory.INSTANCE`.

Notice that you may also use the `configFactory` servlet parameter to define the security configuration.

The `CallbackFilter` can be defined in the `web.xml` file:

```xml
<filter>
  <filter-name>callbackFilter</filter-name>
  <filter-class>org.pac4j.j2e.filter.CallbackFilter</filter-class>
  <init-param>
    <param-name>defaultUrl</param-name>
    <param-value>/</param-value>
  </init-param>
</filter>
<filter-mapping>
  <filter-name>callbackFilter</filter-name>
  <url-pattern>/callback</url-pattern>
</filter-mapping>
```

or using CDI and the `org.pac4j.jee.util.FilterHelper`:

```java
@Named
@ApplicationScoped
public class WebConfig {

    @Inject
    private Config config;

    public void build(@Observes @Initialized(ApplicationScoped.class) ServletContext servletContext) {
        final FilterHelper filterHelper = new FilterHelper(servletContext);

        ...

        final CallbackFilter callbackFilter = new CallbackFilter(config, "/");
        callbackFilter.setRenewSession(true);
        callbackFilter.setMultiProfile(true);
        filterHelper.addFilterMapping("callbackFilter", callbackFilter, "/callback");

        ...
    }
}

```

or using dependency injection via Spring, you can define the `CallbackFilter` as a `DelegatingFilterProxy` in the `web.xml` file:

```xml
<filter>
  <filter-name>callbackFilter</filter-name>
  <filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
</filter>
<filter-mapping>
  <filter-name>callbackFilter</filter-name>
  <url-pattern>/callback</url-pattern>
</filter-mapping>
```
    
and the specific bean in the `application-context.xml` file:

```xml
<bean id="callbackFilter" class="org.pac4j.j2e.filter.CallbackFilter">
  <property name="defaultUrl" value="/" />
</bean>
```