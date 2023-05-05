All the infrastructure is based on Docker Containers, to make it easier, all the configuration was made in docker-compose files, only need some environment variables to have a server working.


## What variables do I need?

**Traefik: Reverse Proxy** `(Only Production)`
- TRAEFIK_DASHBOARD_USERNAME
- TRAEFIK_DASHBOARD_PASSWORD


**Google Domains: DNS Challenger** `(Only Production)`
- GOOGLE_DOMAINS_ACCESS_TOKEN

**GitHub OAuth: Authentication** `(Production/Development)`
- GITHUB_OAUTH_CLIENT_ID
- GITHUB_OAUTH_CLIENT_SECRET

**Redis: InMemory Database** `(Production/Development)`
- REDIS_USERNAME
- REDIS_PASSWORD
- REDIS_HOST
- REDIS_PORT

## How do I start the services?
For development, you need only the variables checked with Development.

> Development

  Use the command `docker compose -f docker-compose.dev.yml --env-file .env up -d` (All inside the .infra folder).

> Production

The same about the development, but with the production env properties. Needs a pipeline to run docker-compose on the server. (Production uses a reverse proxy to encapsulate services on the same server.) It also uses a DNS Challenge through traefik to get the certificates to wildcard domain.