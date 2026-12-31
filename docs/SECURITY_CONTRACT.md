# Auth Service - Security Contract

## 1. Identification

- Service: auth-service
- Contract version: 1.0.0
- Implementation baseline: 08d4c0e
- Owner: Mouad Boulatar

## 2. User JWT authentication

| Property | Value |
|---|---|
| Algorithm | HS256 |
| Token type | Bearer |
| Lifetime | 3600 seconds |
| Signing configuration | DJANGO_SECRET_KEY |
| User roles | ADMIN, CUSTOMER |

Generated JWT claims:

```json
{
  "sub": "<user-uuid>",
  "role": "CUSTOMER",
  "iat": 1798675200,
  "exp": 1798678800
}
```

The timestamps above are illustrative Unix timestamps.

Auth generates sub, role, iat and exp.

Its own JWT validator requires sub, iat and exp and
checks that the corresponding user still exists.

Downstream services may impose additional claim
requirements. Shipping requires the role claim.

## 3. Shared JWT verification

Shipping JWT_SECRET_KEY must match the raw signing key
used by Auth.

Catalog interoperability requires the agreed Base64
representation of the same key when using its historical
JWT configuration.

Actual secret values must never be committed to Git.

The Order-to-Shipping technical JWT uses a separate key
and must not reuse the user JWT signing key.

## 4. OAuth2 authorization

Auth acts as the Authorization Server.

| Property | Value |
|---|---|
| Grant | client_credentials |
| Client type | Confidential |
| Access token | Opaque |
| Token type | Bearer |
| Lifetime | 300 seconds |
| Refresh token | Not issued |
| Default scopes | None |

Only explicitly authorized confidential clients may
request machine access tokens.

## 5. Authorized clients

| Client ID | Authorized scopes |
|---|---|
| accounting-client | payments:read |
| inventory-client | inventory:read inventory:write |
| supplier-client | products:write |

Unknown clients, public clients, unsupported grants,
missing scopes and unauthorized scopes are rejected.

## 6. Token issuance endpoint

POST https://auth-oauth-service:9443/oauth/token/

Headers:

```http
Authorization: Basic <encoded-client-credentials>
Content-Type: application/x-www-form-urlencoded
```

Request body:

```text
grant_type=client_credentials&scope=payments:read
```

Successful response: HTTP 200.

```json
{
  "access_token": "<opaque-access-token>",
  "token_type": "Bearer",
  "expires_in": 300,
  "scope": "payments:read"
}
```

Typical failures:

| HTTP code | Condition |
|---|---|
| 400 | Invalid or unauthorized scope |
| 400 | Missing or empty scope |
| 401 | Invalid client credentials |

Unsupported grant types and public clients are rejected.

OAuth2 machine tokens cannot authenticate user profile
requests as user JWTs.

## 7. Resource Server identities

| Resource Server | Accepted scopes |
|---|---|
| payments-resource-server | payments:read |
| inventory-resource-server | inventory:read inventory:write |
| catalog-resource-server | products:write |

Resource Servers have separate confidential credentials.

External OAuth2 clients cannot use the introspection
endpoint as Resource Servers.

Resource Server identities cannot issue machine tokens
through the configured external-client grant.

## 8. Token introspection endpoint

POST https://auth-oauth-service:9443/oauth/introspect/

Headers:

```http
Authorization: Basic <resource-server-credentials>
Content-Type: application/x-www-form-urlencoded
```

Request body:

```text
token=<opaque-access-token>
```

Active token response: HTTP 200.

```json
{
  "active": true,
  "client_id": "accounting-client",
  "scope": "payments:read",
  "token_type": "Bearer",
  "exp": 1798675500
}
```

Inactive token response: HTTP 200.

```json
{
  "active": false
}
```

The exp value is an illustrative Unix timestamp.

## 9. Introspection validation rules

The Authorization Server checks:

- Resource Server identity and secret.
- Token existence and integrity.
- Token expiration and revocation.
- Associated confidential client application.
- Authorized client scopes.
- Resource Server scope restrictions.
- Absence of unsupported explicit resource indicators.

All token scopes must be permitted for both the issuing
client and the authenticated Resource Server.

| Condition | Response |
|---|---|
| Active token | 200, active=true |
| Unknown, expired or revoked token | 200, active=false |
| Unauthorized Resource Server scope | 200, active=false |
| Unsupported resource indicator | 200, active=false |
| Invalid Resource Server credentials | 401 |
| Missing, empty or duplicate token parameter | 400 |
| Incorrect content type | 400 |
| Unsupported HTTP method | 405 |
| Token exceeding 4096 characters | 200, active=false |
| Non-ASCII or control characters | 200, active=false |

Introspection responses include:

- Cache-Control: no-store
- Pragma: no-cache

## 10. TLS transport

In the LAB9 Kubernetes deployment:

- OAuth2 is exposed through port 9443.
- TLS 1.2 and TLS 1.3 are supported.
- Clients must verify the trusted CA and hostname.
- Django listens on 127.0.0.1:8081.
- NGINX forwards only authorized OAuth2 POST routes
  on the dedicated HTTPS interface.
- OAuth2 routes are blocked on the ordinary HTTP interface.
- OAuth2 client authentication uses confidential secrets.
- Client TLS certificates are not required for this interface.

## 11. Secret management

Kubernetes Secret references:

| Secret | Purpose |
|---|---|
| auth-secret | Django and user JWT signing key |
| postgres-secret | PostgreSQL password |
| auth-oauth-tls | TLS certificate and private key |
| lab9-oauth-ca | Trusted CA |
| lab9-oauth-client-secrets | Six OAuth2 client credentials |

OAuth2 provisioning reads credentials from:

/etc/oauth-clients/<client-id>

Provisioning requires client secrets of at least 43
characters and verifies that they are hashed in the database.

Never commit credentials, private keys or live tokens.

## 12. Resource Server responsibilities

Payment, Inventory and Catalog must independently:

- Authenticate to the introspection endpoint.
- Reject inactive tokens.
- Enforce endpoint-specific scopes.
- Fail closed when token validation is unavailable.
- Enforce business-level authorization.

Accounting access must remain read-only.

Catalog must enforce supplier product ownership in
addition to products:write scope validation.

## 13. Validation evidence

Previous OAuth2 validation results:

| Test category | Passed |
|---|---|
| Token issuance | 17/17 |
| Token introspection | 25/25 |
| HTTPS network tests | 25/25 |
| TLS trust tests | 2/2 |
| Total | 69/69 |

See [LAB9_OAUTH2_VALIDATION.md](LAB9_OAUTH2_VALIDATION.md).

These results validate the Authorization Server and
simulated Resource Server interactions.

Actual business operations on Payment, Inventory and
Catalog require separate integration tests.

## 14. Known limitations

- User JWT logout does not revoke issued JWTs.
- HS256 requires secure distribution of the shared key.
- Automated certificate and credential rotation are
  not implemented.
- URI-based OAuth2 audience validation is not configured.
- Production-grade application serving and additional
  infrastructure hardening remain future improvements.
