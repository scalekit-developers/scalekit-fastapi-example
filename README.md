<p align="center">
  <a href="https://scalekit.com" target="_blank" rel="noopener noreferrer">
    <picture>
      <img src="https://cdn.scalekit.cloud/v1/scalekit-logo-dark.svg" height="64">
    </picture>
  </a>
  <br/>
</p>
<h1 align="center">
  Scalekit FastAPI Example App
</h1>

[![FastAPI](https://img.shields.io/badge/FastAPI-0.68+-green?style=flat-square&logo=fastapi)](https://fastapi.tiangolo.com/)
[![Python](https://img.shields.io/badge/Python-3.8+-blue?style=flat-square&logo=python)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

<h4 align="center">
Scalekit provides auth and actions on behalf of users, with 600+ connectors and 35,000+ tools.

This FastAPI example demonstrates how to implement enterprise authentication flows using Scalekit's Python SDK with modern async web framework patterns.
</h4>

## 🚀 What This Demo Shows

- **Enterprise SSO Integration**: SAML/OIDC authentication flows using Scalekit
- **FastAPI Performance**: High-performance async Python web framework
- **Session Management**: Secure user authentication and cookies
- **OAuth 2.0 Flows**: Authorization code flow with callback handling
- **User Profile Management**: Authenticated user data access
- **Clean API Design**: RESTful endpoints for authentication workflows

## Getting Started

1. [Sign up](https://scalekit.com) for a Scalekit account.
2. Get your `environment_url`, `client_id` and `client_secret` from the Scalekit dashboard.

## How to Run

```sh
# Clone this repo (includes the React frontend submodule)
git clone --recurse-submodules https://github.com/scalekit-developers/scalekit-fastapi-example.git
cd scalekit-fastapi-example
```

```sh
# Install dependencies
pip install -r requirements.txt
```

```sh
# Create .env file from the example
cp .env.example .env
```

```sh
# Update .env with values from the Scalekit dashboard
SCALEKIT_ENVIRONMENT_URL=environment_url
SCALEKIT_CLIENT_ID=client_id
SCALEKIT_CLIENT_SECRET=client_secret
```

```sh
# Run the development server
python3 main.py
```

```sh
# Open http://localhost:8080 with your preferred browser
```

## API Reference
See the [Scalekit API docs](https://docs.scalekit.com) for more information about the API and authentication.
