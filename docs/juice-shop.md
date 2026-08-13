
# OWASP Juice Shop

## Objective

OWASP Juice Shop is the primary vulnerable Web application used in this AppSec laboratory.

The objective is to practice application security testing in a controlled local environment.

## Security Scope

Testing is strictly limited to the locally deployed laboratory instance.

Target:

http://localhost:3000

## Technologies

- Docker
- Node.js
- JavaScript
- OWASP Juice Shop

## Security Topics

The laboratory will cover:

- OWASP Top 10
- Authentication
- Authorization
- Injection
- Cross-Site Scripting (XSS)
- Security Misconfiguration
- Sensitive Data Exposure
- API Security
- Business Logic
- Client-Side Security
- LLM Security

## Deployment

The application is deployed locally using Docker.

```bash
docker pull bkimminich/juice-shop

docker run -d \
  --name juice-shop \
  -p 127.0.0.1:3000:3000 \
  bkimminich/juice-shop
