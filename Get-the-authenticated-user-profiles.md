### 1) Using the `HttpServletRequest`

*pac4j* takes care of populating the `HttpServletRequest` with security information.
In particular it is possible to retrieve a `Principal` via `getUserPrincipal()` (or simply its name, i.e., username or id, via `getRemoteUser()`) and checks the user's roles via `isUserInRole()`.

### 2) Using the `ProfileManager`

Alternatively, you can get the profile of the authenticated user using `profileManager.get(true)` (`false` not to use the session, but only the current HTTP request).
You can test if the user is authenticated using `profileManager.isAuthenticated()`.
You can get all the profiles of the authenticated user (if ever multiple ones are kept) using `profileManager.getAll(true)`.

Example:

```java
WebContext context = new J2EContext(request, response);
ProfileManager manager = new ProfileManager(context);
Optional<CommonProfile> profile = manager.get(true);
```

or

```java
@Named
@RequestScoped
public class ProfileView {

    @Inject
    private WebContext webContext;

    @Inject
    private ProfileManager profileManager;

    public Object getProfile() {
        return profileManager.get(true).orElse(null);
    }
}
```

The retrieved profile is at least a `CommonProfile`, from which you can retrieve the most common attributes that all profiles share. But you can also cast the user profile to the appropriate profile according to the provider used for authentication. For example, after a Facebook authentication:

```java
FacebookProfile facebookProfile = (FacebookProfile) commonProfile;
```
