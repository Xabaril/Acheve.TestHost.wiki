## Common Claims

In the _**TestServerOptions**_ you can configure a collection of common claims that will be included in the _**ClaimsPrincipal**_ instance in addition to the received claims.

```csharp
services.AddAuthentication(TestServerAuthenticationDefaults.AuthenticationScheme)
    .AddTestServer(options =>
    {
        options.CommonClaims = new[]
        {
            new Claim(ClaimTypes.AuthenticationInstant, Iso8601UtcNow()),
        };
    });
```
