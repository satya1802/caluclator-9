# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| Calculator SPA (static hosting) | AWS S3 static website + CloudFront distribution | Static assets (HTML, JS, CSS) built from React 19 | Edge-cached, serves any number of anonymous visitors with no per-user setup | dev |
| Static App Server | AWS App Runner | FastAPI 0.115 on Python 3.12 | Scale-to-low single instance; idle apart from serving static files and health checks | dev |
| PostgreSQL Instance | AWS RDS for PostgreSQL 16 | PostgreSQL 16 | Single small instance, provisioned but unused | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
```mermaid
graph LR
  n_Calculator_SPA__static_hosting_["Calculator SPA (static hosting)<br/>AWS S3 static website + CloudFront distribution"]
  n_Static_App_Server["Static App Server<br/>AWS App Runner"]
  n_PostgreSQL_Instance["PostgreSQL Instance<br/>AWS RDS for PostgreSQL 16"]
  n_Calculator_SPA__static_hosting_ -->|"HTTPS"| n_Static_App_Server
```
<!-- sdlc:auto:end topology -->
