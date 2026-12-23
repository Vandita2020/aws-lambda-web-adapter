# Multi-Tenancy

Lambda Web Adapter supports multi-tenancy by automatically propagating the tenant ID from the Lambda runtime context to your web application.

## How It Works

When the Lambda runtime includes a `tenant_id` in the invocation context, the adapter forwards it as an `X-Amz-Tenant-Id` HTTP header. If no tenant ID is present, the header is omitted.

The adapter removes any `X-Amz-Tenant-Id` header sent by the client, including spellings that use `_` in place of `-` (such as `x_amz_tenant_id`). The header your application receives always comes from the invocation.

## Reading the Tenant ID

```python
# FastAPI
@app.get("/")
def handler(request: Request):
    tenant_id = request.headers.get("x-amz-tenant-id")
```

```javascript
// Express.js
app.get('/', (req, res) => {
    const tenantId = req.headers['x-amz-tenant-id'];
});
```

No additional configuration is required.
