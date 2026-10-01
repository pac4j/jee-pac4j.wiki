You can protect (authentication + authorization) the URLs of web application/services by using the `SecurityFilter`.

**>> Read the [documentation](https://www.pac4j.org/docs/security-filter.html) to understand its behavior and the available options.**

The available options can be set via setters and servlet parameters.


### 1) `web.xml`

Yet, there is no `config` servlet parameter, the `configFactory` servlet parameter may be used instead to define a [configuration](/pac4j/jee-pac4j/wiki/Security-configuration).  
The `configFactory` servlet parameter must be defined at least for one filter: it will be shared with other filters.

The `SecurityFilter` can be defined in the `web.xml` file:

```xml
<filter>
  <filter-name>FacebookAdminFilter</filter-name>
  <filter-class>org.pac4j.jee.filter.SecurityFilter</filter-class>
  <init-param>
    <param-name>configFactory</param-name>
    <param-value>org.pac4j.demo.jee.DemoConfigFactory</param-value>
  </init-param>
  <init-param>
    <param-name>clients</param-name>
    <param-value>FacebookClient</param-value>
  </init-param>
  <init-param>
    <param-name>authorizers</param-name>
    <param-value>isAuthenticated</param-value>
  </init-param>
</filter>
<filter-mapping>
  <filter-name>FacebookAdminFilter</filter-name>
  <url-pattern>/facebook/*</url-pattern>
</filter-mapping>
```


### 2) CDI (JEE)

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

        final SecurityFilter facebookAdminFilter = new SecurityFilter(config, "FacebookClient", "admin,securityHeaders");
        filterHelper.addFilterMapping("facebookAdminFilter", facebookAdminFilter, "/facebookadmin/*");

        ...
    }
}
```


### 3) Spring

It can be defined as a simple JEE filter via Spring:

```java
    @Bean
    public FilterRegistrationBean twitterFilter() {
        final SecurityFilter filter = new SecurityFilter(config(), "TwitterClient");
        final FilterRegistrationBean registrationBean = new FilterRegistrationBean();
        registrationBean.setFilter(filter);
        registrationBean.addUrlPatterns("/twitter/index.html");
        return registrationBean;
    }
```


### 4) Spring Security 5 (Java EE)

The following example uses the legacy `WebSecurityConfigurerAdapter` API with `javaee-pac4j`.
Spring Security 6+ uses Jakarta APIs and `SecurityFilterChain` beans instead; see the
[Spring Security Java configuration documentation](https://docs.spring.io/spring-security/reference/servlet/configuration/java.html).

It can be defined in a Java configuration like any Spring Security filter:

```java
   @Configuration
    @Order(2)
    public static class CasWebSecurityConfigurationAdapter extends WebSecurityConfigurerAdapter {

        @Autowired
        private Config config;

        protected void configure(final HttpSecurity http) throws Exception {

            final SecurityFilter filter = new SecurityFilter(config, "CasClient");

            http
                    .antMatcher("/cas/**")
                    .addFilterBefore(filter, BasicAuthenticationFilter.class)
                    .sessionManagement().sessionCreationPolicy(SessionCreationPolicy.ALWAYS);
        }
    }
```


### 5) Shiro

Or it can be defined in a `shiro.ini` file:

```properties
[main]
saml2SecurityFilter = org.pac4j.jee.filter.SecurityFilter
saml2SecurityFilter.config = $config
saml2SecurityFilter.clients = SAML2Client

[urls]
/saml2/** = saml2SecurityFilter
```

### 6) Asynchronous requests (8.0.4+)

A servlet can call `startAsync()` only if it and every filter in its request chain support asynchronous
operations. With `FilterHelper`, a mapping containing `DispatcherType.ASYNC` enables this support:

```java
filterHelper.addFilterMapping("security", new SecurityFilter(config, "DirectBasicAuthClient"),
    "/api/*", DispatcherType.REQUEST, DispatcherType.ASYNC);
```

An explicit Boolean overrides the default, so asynchronous operations can also be enabled for a
filter mapped only to the initial request:

```java
filterHelper.addFilterMapping("security", new SecurityFilter(config, "DirectBasicAuthClient"),
    true, "/api/*");
```

Without an explicit Boolean or `DispatcherType.ASYNC`, the mapping uses synchronous operation
and defaults to `DispatcherType.REQUEST`. Use `jakarta.servlet.DispatcherType` for Jakarta EE,
or `javax.servlet.DispatcherType` for Java EE. With `web.xml`, set `<async-supported>true</async-supported>`
on the filter and servlet definitions and include any dispatcher mappings the application needs.

For CDI injection outside JSF, also configure [HttpServletResponseFilter](https://github.com/pac4j/jee-pac4j/wiki/Get-the-authenticated-user-profiles#3-cdi-outside-jsf-804).
