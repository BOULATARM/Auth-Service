# Auth Service

Independent authentication and authorization microservice
for the distributed e-commerce platform developed during
the Microservices course.

**Author:** Mouad Boulatar

## 1. Overview

The Auth Service manages user registration, authentication,
JWT issuance, user profiles, role-based authorization,
Kafka user events and OAuth 2.0 authorization.

This repository contains only the Auth microservice source
code and its dedicated deployment configurations.

## 2. Technology Stack

- Python 3.12
- Django
- Django REST Framework
- PostgreSQL / SQLite
- PyJWT
- Apache Kafka
- Django OAuth Toolkit
- Docker
- Kubernetes
- NGINX TLS sidecar

## 3. Features

- User registration and authentication
- Password hashing
- JWT authentication with HS256
- ADMIN and CUSTOMER roles
- Authenticated user profiles
- Kafka UserCreated events
- OAuth 2.0 Client Credentials grant
- Client-specific OAuth scopes
- Authenticated token introspection
- Kubernetes horizontal pod autoscaling
- TLS-protected OAuth endpoints through NGINX

## 4. API Endpoints

| Method | Endpoint | Access |
| --- | --- | --- |
| POST | /api/auth/register/ | Public |
| POST | /api/auth/login/ | Public |
| GET | /api/auth/me/ | Authenticated |
| POST | /api/auth/logout/ | Authenticated |
| POST | /oauth/token/ | OAuth client credentials |
| POST | /oauth/introspect/ | Authorized resource server |

Legacy /api/users/ routes remain available for compatibility.

## 5. Repository Structure

    Auth-Service/
    |-- config/
    |-- users/
    |   |-- migrations/
    |   |-- authentication.py
    |   |-- kafka_producer.py
    |   |-- oauth_introspection.py
    |   |-- oauth_scopes.py
    |   |-- oauth_validator.py
    |   |-- provision_oauth_clients.py
    |   |-- tests.py
    |   |-- test_oauth2.py
    |   |-- test_oauth_introspection.py
    |-- kubernetes/
    |-- docs/
    |-- Dockerfile
    |-- requirements.txt
    |-- manage.py
    |-- .env.example
    |-- README.md

## 6. Local Development

Python 3.12 is required.

```bash
python -m venv .venv
pip install -r requirements.txt
```

Activate the virtual environment before installing dependencies.

Copy .env.example to .env and replace the placeholder
DJANGO_SECRET_KEY with a randomly generated secret.

Generate a development key:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

Run migrations and start the development server:

```bash
python manage.py migrate
python manage.py runserver 0.0.0.0:8081
```

SQLite is used when POSTGRES_HOST is not configured.
Kafka event delivery is disabled when
KAFKA_BOOTSTRAP_SERVERS is empty.

## 7. Docker

Target release image:

    mouadboulatar/dsbd-auth:1.0.0

Build locally:

```bash
docker build -t dsbd-auth:local .
```

Start the development container:

```bash
docker run --rm -p 127.0.0.1:8081:8081 --env-file .env dsbd-auth:local sh -c "python manage.py migrate && python manage.py runserver 0.0.0.0:8081 --noreload"
```

The SQLite database in this example is temporary.
Use PostgreSQL for persistent distributed deployments.

The development server is not intended for production.

## 8. Automated Tests

```bash
python manage.py test users.tests users.test_oauth2 users.test_oauth_introspection --verbosity=2
```

Validation performed on December 30, 2026:

| Test suite | Passed |
| --- | --- |
| Authentication, JWT and Kafka | 12/12 |
| OAuth2 token issuance | 17/17 |
| OAuth2 token introspection | 25/25 |
| Total | 54/54 |

Tests were executed inside the independently built
Docker image using a temporary SQLite database.

## 9. OAuth 2.0 Scopes

| Client | Authorized scopes |
| --- | --- |
| Accounting | payments:read |
| Inventory | inventory:read, inventory:write |
| Supplier | products:write |

Access tokens expire after 300 seconds.

Resource servers must enforce their business authorization
rules, including supplier product ownership.

## 10. Kubernetes Deployment

Dedicated Kubernetes manifests are available under kubernetes/.

The distributed deployment requires:

- PostgreSQL and the auth_db database
- Kafka and the auth-events topic
- auth-secret
- postgres-secret
- auth-oauth-tls
- lab9-oauth-client-secrets
- Kubernetes Metrics Server for HPA

OAuth client credentials and TLS private keys must be
provisioned securely outside the Git repository.

The NGINX sidecar provides TLS protection for OAuth
endpoints and remains a separate container.

The Auth application image does not contain PostgreSQL,
Kafka, Shipping Service or the API Gateway.

## 11. Validation Documentation

- [Kafka Events](docs/EVENTS.md)
- [HPA Validation](docs/LAB9_HPA_VALIDATION.md)
- [JWT Validation](docs/LAB9_JWT_VALIDATION.md)
- [OAuth2 Validation](docs/LAB9_OAUTH2_VALIDATION.md)

The LAB9 documents preserve historical integration results.
Some commands and paths refer to the original team repository.

## 12. Team Integration

This microservice is part of the distributed e-commerce
architecture developed throughout the semester.

The collective repository contains the API Gateway,
shared infrastructure, integration configurations
and team-level documentation.

Standalone SQLite tests do not replace complete
distributed integration testing.

## 13. Security

- Never commit actual credentials or private keys.
- Use a randomly generated JWT signing key.
- Configure TLS for distributed deployments.
- Store deployment credentials in Kubernetes Secrets.
- Keep database backups outside the source repository.
- Do not expose development endpoints publicly.

## Academic Project

Master Big Data and Data Science
Microservices Course - Academic Year 2026/2027

## Integration Contracts

The following documents define the service interfaces
and integration requirements:

| Contract | Description |
|---|---|
| [REST API](docs/API_CONTRACT.md) | Endpoints, schemas and business rules |
| [Security](docs/SECURITY_CONTRACT.md) | User JWT, OAuth2, introspection and TLS |
| [Kafka Events](docs/EVENTS.md) | Event schemas and publication behavior |

The contracts distinguish source-audited behavior,
previous test evidence and pending collective integration.
