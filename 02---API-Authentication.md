# Authentication with Samedis.care API

## Introduction
Authentication is an essential aspect of accessing and securing resources in the Samedis.care API. We utilize Bearer tokens provided by our Identity Management solution to ensure secure and authorized access to our API endpoints. This page provides an overview of the authentication process and important details regarding token acquisition and refreshing.

## Obtaining a Bearer Token
To obtain a Bearer authentication token for your users, you need to redirect them to the Identity Management login page: `https://ident.services/login/{APP_NAME}`. The login page accepts the following optional query parameters:

- `redirect_host`: The target redirection URL, such as `https://my-app/user/visited/this/without/session`. The target hostname is validated against a whitelist. If the supplied hostname is not on the whitelist, the user is redirected to the domain linked with your application.

After the user logs in, they are redirected to `/authenticated` on your site. The following parameters are passed as an anchor (accessible via `window.location.hash` in your frontend):

- `token` (string): The user's Bearer token.
- `token_expire` (Unix Timestamp in milliseconds): The expiration date of the token.
- `refresh_token` (string): Token used to obtain a new Bearer token.
- `remember_me` (boolean): Indicates whether the user has checked "remember me." If true, you should persist the token, `token_expire`, and `refresh_token`. Otherwise, you should store them as client-side cookies to remove them when the user closes their browser.
- `redirect_path` (string, may be empty): The pathname of the URL passed to the login site as `redirect_host`, such as `/user/visited/this/without/session`.
- `invite_token` (string, may be empty): User invitation token (if the login comes from an invite email).

## Refreshing the Bearer Token
To refresh the Bearer token using a `refresh_token`, please refer to the API documentation for the following endpoint: `/api/v1/{APP_NAME}/oauth/token`. The API documentation provides detailed instructions and examples on how to utilize the refresh token to obtain a new Bearer token.

## Identity Management Swagger Documentation
For further information and specific details about the Identity Management solution and its integration with our API, you can refer to the Swagger documentation available at [https://ident.services/api-docs/](https://ident.services/api-docs/). The Swagger documentation provides comprehensive information about the available endpoints, request/response schemas, and other relevant details related to Identity Management.

## Conclusion
The Samedis.care API utilizes Bearer tokens provided by our Identity Management solution to ensure secure authentication and authorized access to our resources. By following the process outlined above, you can obtain and refresh Bearer tokens for your users, enabling seamless and secure integration with our API endpoints.

For any further assistance or inquiries regarding authentication, please refer to the API documentation or contact our support team.
