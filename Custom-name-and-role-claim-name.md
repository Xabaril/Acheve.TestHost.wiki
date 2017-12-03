## Name and Role claim names

In order to maintain backwards compatibility there are 2 claim types with special treatment: **name** and **role**.

```
services.AddAuthentication(TestServerAuthenticationDefaults.AuthenticationScheme)
    .AddTestServerAuthentication(options =>
    {
        options.NameClaimType = "name";
        options.RoleClaimType = "role";
    });
```

### Name

Name claim type will be used when you request a _**claimsPrincipal.Identity.Name**_ property. By default the infrastucture use the value of _**ClaimTypes.Name**_ property which is **"http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name"**. 

If your identity provider use another type for this claim you should change the default value. For example, if you use IdentityServer to issue the JWT tokens, by default it uses the **"name"** type for this claim.

### Role
Role claim type will be used when you call claimsPrincipal.IsInRole("Administrator"). By default the infrastucture use the value of _**ClaimTypes.Role**_ property which is **"http://schemas.microsoft.com/ws/2008/06/identity/claims/role"**.

If your identity provider use another type for this claim you should change the default value.