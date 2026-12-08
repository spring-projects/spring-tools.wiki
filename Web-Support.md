## Web Support

Tooling for Spring MVC and Spring WebFlux applications, covering both programming models: annotation-based controllers and functional endpoints.

### Request mappings

Request mappings from `@RequestMapping` and friends, from WebMvc.fn router functions and from WebFlux functional routes are indexed and available as symbols (`@/` in [Navigation](Navigation)). For running apps the mappings are shown as [live hovers](Live-Application-Information#live-request-mappings) ([[/images/new.svg]] including WebMvc.fn functions), and `//` opens an endpoint of a running app in the browser.

### Functional endpoints (WebFlux and WebMvc.fn)

- Routes defined with router function builders are indexed as request mappings.
- Placing the cursor in a WebFlux route highlights the related parts of the route.
- A code lens on router function methods converts them to the builder pattern.
- A **code lens on handler functions** shows the request mapping path (for the common pattern of one class defining the routes and another one hosting the handler functions, see the [Reactive REST Service guide](https://spring.io/guides/gs/reactive-rest-service)).

[[/images/webflux-functional-rm-codelens-eclipse.png|Code lens on WebFlux handler functions (Eclipse)]]

### HTTP clients

`@HttpExchange` interfaces are indexed as well, so their endpoints are searchable via Go to Symbol.

### Web configuration

A code lens on controller classes shows the web configuration that applies to them (`boot-java.java.codelens-web-configs-on-controller-classes`, on by default).

### API versioning

For Spring Framework 7 / Spring Boot 4 API versioning, the tools validate the version configuration in Java code and in properties files:

- `API_VERSIONING_NOT_CONFIGURED`: versions are used in mappings but versioning is not configured
- `API_VERSION_SYNTAX_ERROR`: a version that cannot be parsed
- the path segment strategy combined with other strategies, or a strategy configured more than once

[[/images/new.svg]] Live request mapping URLs of versioned endpoints contain the API version in the version path segment.

Quick fixes add the missing versioning configuration. Severities can be changed in the "Boot 4.x" validation category, see [Validations and Quick Fixes](Validations-And-Quick-Fixes).

### Content assist

Handler method templates (`@GetMapping`, `@PostMapping`, ...), see [Content Assist](Content-Assist).
