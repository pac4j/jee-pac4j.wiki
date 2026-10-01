Use Java 17 or later and add the required dependencies:

- `org.pac4j:jakartaee-pac4j:8.0.4` for Jakarta EE 9+ applications using `jakarta.*` APIs.
- Alternatively, `org.pac4j:javaee-pac4j:8.0.4` for Java EE 8 applications using `javax.*` APIs. This module is deprecated; prefer Jakarta EE for new applications.
- The appropriate pac4j [submodules](https://www.pac4j.org/docs/clients.html), using **6.5.9** to match this release: `pac4j-oauth` for OAuth support, `pac4j-cas` for CAS, `pac4j-ldap` for LDAP, etc.

For example, a Jakarta EE application using OpenID Connect needs:

```xml
<dependency>
  <groupId>org.pac4j</groupId>
  <artifactId>jakartaee-pac4j</artifactId>
  <version>8.0.4</version>
</dependency>
<dependency>
  <groupId>org.pac4j</groupId>
  <artifactId>pac4j-oidc</artifactId>
  <version>6.5.9</version>
</dependency>
```

The servlet and CDI APIs are supplied by the application server. Lombok is used to build the library;
applications consuming the released JAR do not need to enable Lombok annotation processing for it.
The library CI verifies builds on Java 17 and 25.

Released artifacts are available on Maven Central: [Jakarta EE](https://central.sonatype.com/artifact/org.pac4j/jakartaee-pac4j/8.0.4)
and [Java EE](https://central.sonatype.com/artifact/org.pac4j/javaee-pac4j/8.0.4).
