# Authentication with Samedis.care API

## Introduction
Authentication is an essential aspect of accessing and securing resources in the Samedis.care API. We utilize Bearer tokens provided by our Identity Management solution to ensure secure and authorized access to our API endpoints. This page provides an overview of the authentication process and important details regarding token acquisition and refreshing.

## Obtaining a Bearer Token through API
To obtain a Bearer token for API usage, you can send a POST request to the following URL:

```http
POST https://ident.services/api/v1/samedis-care/oauth/token
```

Include the following JSON payload in the request body:

```json
{
    "grant_type": "password",
    "email": "{{SAMEDIS_USER}}",
    "password": "{{SAMEDIS_PASSWORD}}"
}
```

### Response Format
Upon a successful request, you will receive a JSON response similar to the following:

```json
{
    "data": {
        "id": "{{USER_ID}}",
        "type": "user",
        "attributes": {
            "id": "{{USER_ID}}",
            "email": "{{USER_EMAIL}}",
            // ... additional user attributes
        }
    },
    "meta": {
        "msg": {
            "success": true
        },
        "token": "{{BEARER_TOKEN}}",
        "refresh_token": "{{REFRESH_TOKEN}}",
        "expires_in": {{TOKEN_EXPIRATION_IN_SECONDS}},
        "redirect_url": "{{REDIRECT_URL}}",
        "app": "samedis-care",
        // ... additional metadata
    }
}
```

## Refreshing the Bearer Token
To refresh a Bearer token, send a POST request to the following URL:

```http
POST https://ident.services/api/v1/samedis-care/oauth/token
```

Include the following JSON payload in the request body:

```json
{
    "grant_type": "refresh_token",
    "refresh_token": "{{REFRESH_TOKEN}}"
}
```

### Response Format for Refreshing Token
Upon successfully refreshing the token, you will receive a JSON response similar to the one for obtaining a new Bearer token:

```json
{
    "data": {
        "id": "{{USER_ID}}",
        "type": "user",
        "attributes": {
            "id": "{{USER_ID}}",
            "email": "{{USER_EMAIL}}",
            // ... additional user attributes
        }
    },
    "meta": {
        "msg": {
            "success": true
        },
        "token": "{{NEW_BEARER_TOKEN}}",
        "refresh_token": "{{NEW_REFRESH_TOKEN}}",
        "expires_in": {{NEW_TOKEN_EXPIRATION_IN_SECONDS}},
        "redirect_url": "{{REDIRECT_URL}}",
        "app": "samedis-care",
        // ... additional metadata
    }
}
```

## Example Usage: Accessing API with Bearer Token
To access the Samedis.care API using the obtained Bearer token, you can use the following `curl` command as an example:

```bash
curl --location 'https://samedis.care/api/v4/get_current_user' --header 'Authorization: Bearer {{BEARER_TOKEN}}'
```

Replace `{{BEARER_TOKEN}}` with the actual Bearer token you've obtained.

## Identity Management Swagger Documentation
For further information and specific details about the Identity Management solution and its integration with our API, you can refer to the Swagger documentation available at [https://ident.services/api-docs/](https://ident.services/api-docs/). The Swagger documentation provides comprehensive information about the available endpoints, request/response schemas, and other relevant details related to Identity Management.

## Conclusion
The Samedis.care API utilizes Bearer tokens provided by our Identity Management solution to ensure secure authentication and authorized access to our resources. By following the process outlined above, you can obtain and refresh Bearer tokens for your users, enabling seamless and secure integration with our API endpoints.

For any further assistance or inquiries regarding authentication, please refer to the API documentation or contact our support team.