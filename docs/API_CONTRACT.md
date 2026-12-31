# Auth Service - REST API Contract

## 1. Contract identification

- Service: auth-service
- Contract version: 1.0.0
- Implementation baseline: 08d4c0e
- Owner: Mouad Boulatar
- Repository: https://github.com/BOULATARM/Auth-Service
- Target Docker image: mouadboulatar/dsbd-auth:1.0.0
- Status: source-audited and previously tested

The Docker image publication must be verified separately.

## 2. Responsibilities

The Auth Service manages user registration, authentication,
user profiles, user JWT issuance and machine-to-machine
OAuth2 authorization.

The service owns its authentication data.

## 3. Network interfaces

| Interface | Address |
|---|---|
| Kubernetes REST service | http://auth-service:8081 |
| Gateway prefix | /auth |
| OAuth2 service | https://auth-oauth-service:9443 |
| Internal Django listener in Kubernetes | 127.0.0.1:8081 |

Gateway requests use the /auth prefix, which is removed
before forwarding the request.

OAuth2 endpoints use the dedicated HTTPS interface.

## 4. REST endpoints

| Method | Endpoint | Authorization | Success |
|---|---|---|---|
| POST | /api/auth/register/ | Public | 201 |
| POST | /api/auth/login/ | Public | 200 |
| GET | /api/auth/me/ | User JWT | 200 |
| POST | /api/auth/logout/ | User JWT | 200 |

The user endpoints also support routes without the final
slash and the legacy /api/users/ prefix.

JSON is used for user REST requests and responses.

## 5. Register a user

POST /api/auth/register/

Request:

```json
{
  "name": "Example User",
  "email": "user@example.com",
  "password": "<valid-password>"
}
```

Successful response: HTTP 201.

```json
{
  "message": "Utilisateur créé avec succès",
  "user": {
    "id": "<user-uuid>",
    "name": "Example User",
    "email": "user@example.com",
    "role": "CUSTOMER",
    "created_at": "<ISO-8601-timestamp>"
  }
}
```

Business rules:

- Name is limited to 150 characters.
- Email must be valid and unique.
- Email is normalized to lowercase.
- Password validation is enforced.
- Passwords are stored as hashes.
- Public registration assigns the CUSTOMER role.
- Concurrent duplicate registrations are handled.
- Successful registration schedules a UserCreated event
  after the database transaction commits.

Invalid registration returns HTTP 400.

## 6. Login

POST /api/auth/login/

Request:

```json
{
  "email": "user@example.com",
  "password": "<valid-password>"
}
```

Successful response: HTTP 200.

```json
{
  "message": "Connexion réussie",
  "token": "<user-jwt>",
  "access_token": "<user-jwt>",
  "token_type": "Bearer",
  "expires_in": 3600,
  "user": {
    "id": "<user-uuid>",
    "name": "Example User",
    "email": "user@example.com",
    "role": "CUSTOMER",
    "created_at": "<ISO-8601-timestamp>"
  }
}
```

The token and access_token fields contain the same JWT.

Invalid request data returns HTTP 400.
Invalid credentials return HTTP 401.

## 7. Current user profile

GET /api/auth/me/

Authorization: Bearer <user-jwt>

Returns HTTP 200 with the authenticated user's profile.

The profile contains:

- id
- name
- email
- role
- created_at

Missing, invalid or expired credentials return HTTP 401.

## 8. Logout

POST /api/auth/logout/

Authorization: Bearer <user-jwt>

Successful logout returns HTTP 200.

Logout does not revoke an already issued JWT on the server.
Clients must remove their locally stored token.

The token remains valid until expiration unless another
validation condition fails.

## 9. HTTP status codes

| Code | Meaning |
|---|---|
| 200 | Successful request |
| 201 | User created |
| 400 | Invalid request or registration conflict |
| 401 | Invalid or missing authentication |
| 405 | Unsupported HTTP method |

Validation error bodies may depend on the serializer.
A universal error envelope is not currently guaranteed.

## 10. Database ownership

- Database: auth_db
- Production-like lab database: PostgreSQL
- Local development and isolated tests may use SQLite.

Other microservices must not directly modify Auth tables.

## 11. Event integration

- Kafka topic: auth-events
- Event: UserCreated
- Schema version: 1
- Partition key: aggregateId

See [EVENTS.md](EVENTS.md).

## 12. Security

See [SECURITY_CONTRACT.md](SECURITY_CONTRACT.md).

## 13. Validation evidence

The previous regression campaign passed:

- REST, JWT and Kafka: 12/12
- OAuth2 token issuance: 17/17
- OAuth2 introspection: 25/25

Total: 54/54 automated tests.

This documentation audit does not represent a new test run.

## 14. Known limitations

- User JWT logout does not provide server-side revocation.
- Kafka publication is best effort after commit.
- Transactional Outbox is not implemented.
- Full business integration with external OAuth2 Resource
  Servers remains subject to collective validation.
