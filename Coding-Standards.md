# [Front-end] Coding Standards
## React (core standards)
We will be following the Airbnb React coding standards.
>[Airbnb React](https://airbnb.io/javascript/react/)
## React (beyond the Airbnb standards)
These are team specific standards that go beyond the core Airbnb standards.
### Data Services
- All UI components should talk to the server through a service
- Do use the Axios library for fetching data

## Front-end Assets
- Third party assets should be managed in the main.scss file.

----
# [Back-end] Coding Standards
Coding standards will be enforced using StyleCop. 
>[StyleCop](https://github.com/DotNetAnalyzers/StyleCopAnalyzers)

## Additional Coding Standards

### Documenting API Endpoints
- Each endpoint should provide all the responses possible from the endpoint.
- Each endpoint should create and return the response following the same pattern.
```
[HttpGet("resources/{resourceId}", Name = "GetResourceDetailsByResourceGuid")]
[ProducesHttpStatusCode(HttpStatusCode.BadRequest)]
[ProducesHttpStatusCode(HttpStatusCode.NotFound)]
[ProducesHttpStatusCode(HttpStatusCode.InternalServerError)]
[ProducesHttpStatusCode(typeof(WebApiResponse<ClinicianResponse>), HttpStatusCode.OK)]
public async Task<IActionResult> GetResourceDetailsByResourceGuid(Guid resourceId)
{
    var response = await _resourceLogic.GetResourceDetailsByResourceIdAsync(resourceId);

    if (response != null)
    {
        return Ok(new WebApiResponse<ResourceResponse>(response));
    }

    return NotFound();
}
```

----
# SOLID Principles
Learn them, live them, love them!  
>[SOLID Principles](https://en.wikipedia.org/wiki/SOLID)
