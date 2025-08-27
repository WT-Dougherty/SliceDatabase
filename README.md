# PostgreSQL Container Built Using Docker Compose
This Docker Compose configuration provisions a PostgreSQL database with SSL enabled for encrypted connections. I'm currently using it for the development of Slice Social’s database. In this setup, SSL relies on self-signed certificates; production-grade features such as CA-signed certificates, automated key rotation, and certificate refresh will be added before deployment. Nonetheless, this configuration is adequate for development and provides the foundation for a finished production-ready database.

# Commands
```bash
# commands follow the form:
docker compose 'arg'
```