# Request Paths

Lambda Web Adapter forwards the request path to your web application as it arrives in the Lambda event. It percent-encodes only the characters a URL path cannot contain, such as spaces and non-ASCII characters (`/Año` is forwarded as `/A%C3%B1o`). It does not resolve `.` or `..` segments, and it does not turn `\` into `/`.

This keeps your application in agreement with the front end. API Gateway and ALB choose a route, and any authorizer attached to it, from the path they see. If the path changed on its way to your application, a request could be authorized for one route and served by another.

## Rejected paths

The adapter answers `400 Bad Request`, without forwarding the request, when the path contains any of these, either as received or after one round of percent-decoding:

- a `.` or `..` segment, including encoded forms such as `%2e%2e` or `.%2E`
- a backslash, `\` or `%5c`

It also rejects a path with a raw (unencoded) tab, line feed or carriage return, because URL parsers drop those characters and would change the route.

For example, all of these are rejected:

| Path | Why |
|---|---|
| `/public/../admin` | `..` segment |
| `/public/%2e%2e/admin` | `..` segment once decoded |
| `/public/..%5cadmin` | backslash once decoded |
| `/public/..;x=1/admin` | `..` segment once the `;x=1` path parameter is dropped, as servlet containers do |

Other segments that contain dots, such as `.well-known`, `..foo` or `...`, are forwarded as usual.

Many web frameworks decode the path and then resolve dot segments, and some treat `\` as `/`. Without this check, `/public/%2e%2e/admin` could pass an open `/public/{proxy+}` route at the edge and then be served as `/admin`.

The adapter logs each rejected request at `WARN` level with the path it refused.

## Recommendations

Protect sensitive routes in your application as well as at the edge. In API Gateway, catch-all routes such as `$default` or `/{proxy+}` accept any path that no other route matches, so they need the same care as the routes they sit next to.
