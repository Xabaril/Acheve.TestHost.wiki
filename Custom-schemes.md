## Default Scheme

By default, _Acheve.TestHost_ uses the **TestServer** scheme.

This is Ok if you have in your API _**Authorize**_ attributes or _**Authorization Policies**_ that not specify the _**AuthenticationSchemes**_ to use.

## Custom Scheme

But in some scenarios, where you have more than one authentication schema configured, you may want to ensure that the authentication and authorization happens against a specific authentication scheme.

We can do this by setting the _**AuthenticationSchemes**_ in the Authorize attribute or in the authorization policy.

```
[Authorize(AuthenticationSchemes = "Bearer")]
[HttpGet("schema")]
public IActionResult ValuesWithSchema()
{
    return Ok(new[] { "Value1", "Value2" });
}
```

In this case, we should register the TestServer authentication handler with the schema we expect to use:

```
public void ConfigureServices(IServiceCollection services)
{
    services.AddAuthentication(TestServerAuthenticationDefaults.AuthenticationScheme)
        .AddTestServerAuthentication("Bearer");

    var mvcCoreBuilder = services.AddMvcCore();
    ApiConfiguration.ConfigureCoreMvc(mvcCoreBuilder);
}
```

So in this scenario, the TestServerAuthentication mimics the authentication scheme expected by the API.