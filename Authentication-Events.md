Starting in version 2.0.0 we have introduced a custom events class that expose four different events that can help you to understand how this thing works or customize advanced usage scenarios.

You can use these events in the standard way:

```
public void ConfigureServices(IServiceCollection services)
{
    services.AddAuthentication(TestServerDefaults.AuthenticationScheme)
        .AddTestServer(options =>
        {
            options.Events = new TestServerEvents
            {
                OnMessageReceived = context => Task.CompletedTask,
                OnTokenValidated = context => Task.CompletedTask,
                OnAuthenticationFailed = context => Task.CompletedTask,
                OnChallenge = context => Task.CompletedTask
            };
        })

    var mvcCoreBuilder = services.AddMvcCore()
        .SetCompatibilityVersion(CompatibilityVersion.Version_2_2);

    ApiConfiguration.ConfigureCoreMvc(mvcCoreBuilder);
        }
```

### OnMessageReceived

By default, the _TestServer_ sends the claims information from the test in a custom request header. Something like this:

```
Header name: X-TestServerAuthentication-{scheme}
Header value: {scheme} [serialized data]
```

In this event you have the chance to access the full authentication context with two main purposes:
* Set the Token value of the context from other source. For example, you send a custom header with a value that identify a serialized **AuthenticationTicket** in a database. You can set ```context.Ticket = "Your serialized ticket"``` instead of use the **.WithIdentity** extension methods.

```
    .AddTestServer(options =>
    {
        options.Events = new TestServerEvents
        {
            OnMessageReceived = context =>
            {
                string ticketId = context.Request.Headers["X-Custom-Header"];
                                                      
                context.Token = myTicketProvider.GetSerializedTokenFromId(ticketId);

                return Task.CompletedTask;
            }
        };
    });
```
* Completely bypass the handler and call the _Success_, _Fail_ or _NoResult_ methods in the event. In this case, the handler will use the authentication context result.
```
    .AddTestServer(options =>
    {
        options.Events = new TestServerEvents
        {
            OnMessageReceived = context =>
            {
                string principalId = context.Request.Headers["X-Custom-Header"];
                                                       
                context.Principal = myPrincipalProvider.GetPrincipalFromId(principalId);
                            
                context.Success(); // Will produce a success authentication

                return Task.CompletedTask;
            }
        };
    });
```