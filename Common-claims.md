## Common Claims

You can configure common claims that will be issued to the _**ClaimsPrincipal**_ in addition to the received claims.

```
            services.AddAuthentication(TestServerAuthenticationDefaults.AuthenticationScheme)
                .AddTestServerAuthentication(options =>
                {
                    options.CommonClaims = new[]
                    {
                        new Claim(ClaimTypes.AuthenticationInstant, Iso8601UtcNow()),
                    };
                 });
```
