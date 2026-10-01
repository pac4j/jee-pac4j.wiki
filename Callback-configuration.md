You need to define a callback endpoint using the `CallbackFilter` only for web applications (that is for `IndirectClient`). The callback endpoint must not be protected.

**>> Read the [documentation](https://www.pac4j.org/docs/callback-endpoint.html) to understand its behavior and the available options.**

The available options can be set via setters and servlet parameters.


### 1) `web.xml`

Yet, there is no `config` servlet parameter, the `configFactory` servlet parameter may be used instead to define a [configuration](/pac4j/jee-pac4j/wiki/Security-configuration).  
The `configFactory` servlet parameter must be defined at least for one filter: it will be shared with other filters.

The `CallbackFilter` can be defined in the `web.xml` file:

```xml
<filter>
  <filter-name>callbackFilter</filter-name>
  <filter-class>org.pac4j.jee.filter.CallbackFilter</filter-class>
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


### 2) CDI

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
<bean id="callbackFilter" class="org.pac4j.jee.filter.CallbackFilter">
  <property name="defaultUrl" value="/" />
</bean>
```


### 3) Spring

It can be defined as a simple JEE filter via Spring:

```java
    @Bean
    public FilterRegistrationBean callbackFilter() {
        final CallbackFilter filter = new CallbackFilter(config());
        final FilterRegistrationBean registrationBean = new FilterRegistrationBean();
        registrationBean.setFilter(filter);
        registrationBean.addUrlPatterns("/callback");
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
    @Order(5)
    public static class CallbackWebSecurityConfigurationAdapter extends WebSecurityConfigurerAdapter {

        @Autowired
        private Config config;

        protected void configure(final HttpSecurity http) throws Exception {

            final CallbackFilter callbackFilter = new CallbackFilter(config);

            http
                    .antMatcher("/callback*")
                    .addFilterBefore(callbackFilter, BasicAuthenticationFilter.class)
                    .csrf().disable();
        }
    }
```


### 5) Shiro

Or it can be defined in a `shiro.ini` file:

```properties
[main]
callbackFilter = org.pac4j.jee.filter.CallbackFilter
callbackFilter.config = $config

[urls]
/callback = callbackFilter
```
