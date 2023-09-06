# Samedis.care API

## Introduction
At Samedis.care, we utilize a RESTful API to enable communication and data exchange between different components of our application ecosystem. This wiki page provides an overview of our use of the REST API and its integration with our frontend applications.

## REST API Overview
REST (Representational State Transfer) is an architectural style for designing networked applications. It provides a set of guidelines and constraints that allow for scalable and interoperable communication between client and server systems. Our REST API follows these principles to ensure a consistent and efficient interaction with our backend services.

## API Documentation
The documentation for our REST API is available in the Swagger format. Swagger is an open-source toolset that allows developers to design, build, document, and consume RESTful web services. You can access the Swagger documentation for our API at [https://app.samedis.care/api-docs/](https://app.samedis.care/api-docs/). The Swagger documentation provides detailed information about the available endpoints, request/response schemas, authentication requirements, and other relevant details.

## API Integration
All our applications, including the frontend accessible at [https://app.samedis.care](https://app.samedis.care), are built on top of the Samedis.care REST API. This integration allows our frontend to retrieve and update data from the backend services, ensuring a seamless user experience.

To interact with the API, clients can make HTTP requests to the appropriate endpoints using various HTTP methods such as GET, POST, PUT, and DELETE. The endpoints are designed to perform specific actions or retrieve specific resources. The API responds with JSON-encoded data.

## API Versioning
We follow a versioning scheme for our API to ensure backward compatibility while introducing new features and improvements. Each version is denoted by a number (e.g., v1, v2, v3), and for every breaking API change, the number is incremented. This allows us to introduce changes without affecting the functionality of previous versions.

All previous API endpoints are still available in the new versions, ensuring that existing integrations and applications can continue to function without disruption. By incrementing the version number, we provide clarity and transparency regarding the API changes and help developers manage the transition to newer versions.

For detailed guidance on upgrading to a new API version, please refer to the [API Versions](https://github.com/Samedis-care/samedis-care-community/wiki/05---API-Versions) section of this wiki and follow the according Upgrade Guide.


## Authentication and Authorization
Our REST API employs authentication and authorization mechanisms to ensure secure access and protect sensitive data. Depending on the endpoint and the functionality being accessed, different authentication methods might be required. The Swagger documentation provides information about the authentication requirements for each endpoint.

For detailed information on how to authenticate your application, please refer to the [Authentication](https://github.com/Samedis-care/samedis-care-community/wiki/02---API-Authentication) section of this wiki.

## Rate Limiting
To maintain the stability and availability of our services, our REST API applies rate limiting. This means that the API enforces a maximum number of requests that can be made within a certain time period. If the rate limit is exceeded, the API may respond with an appropriate error message, and subsequent requests will be temporarily blocked.

Should you require higher rate limits, please refer to our **Sync API** addon.

