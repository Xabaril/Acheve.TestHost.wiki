You know... authentication is hard :-)

Sometimes a single scheme is not enough to handle our authentication requirements. In fact, you can see that in the **ClaimsPrincipal** class we have a _collection_ of identities, so we can use more than one authentication scheme in one request and each one will create a new **ClaimsIdentity** that will be included in the ClaimsPrincipal instance.

To allow this scenario to work, you must configure three elements:

### Register a TestServer for each scheme

### Use AuthenticationSchemes

### Add a call to .WithIdentity for scheme in the request