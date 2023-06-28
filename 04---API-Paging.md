# API Paging

## Introduction
Paging is an essential aspect of working with large datasets in the Samedis.care API. It allows you to retrieve data in smaller, manageable chunks rather than receiving all records at once. This page provides an overview of the available query parameters for paging and how to work with the response's meta information.

## Query Parameters for Paging
The following query parameters are available for paging:

- `page`: Specifies the page number to retrieve. For example, `page=1` retrieves the first page.
- `per_page`: Specifies the number of records per page. The maximum value is 250. For example, `per_page=10` retrieves 10 records per page.
- `padding`: Manually adjusts the database offset. The formula used is `(page * per_page) + padding`.

## Response Meta Information
Each API response contains a `meta` part that provides information about the paging parameters and additional details. The `meta` part includes details such as the version of the Git commit used for the response, JSON API options, the total number of records available, and information about the success or error status of the request.

```json
{
  "data": [...],
  "meta": {
    "git_version": "2d7f59778f265782a1d6f9915de29a01fea2e99d",
    "json_api_options": {
      "limit": 10,
      "page": 1,
      "padding": 0,
      "include": [],
      "fields": {}
    },
    "total": 1,
    "msg": {
      "success": true,
      "error": null
    }
  }
}
```

## Retrieving the Total Number of Records
If you only need to retrieve the total number of records without fetching the actual data, you can set `per_page=0` in your API request. The response will include the `total` field in the meta part, allowing you to quickly obtain the count of available records.

## Conclusion
Paging is a powerful mechanism in the Samedis.care API that enables efficient handling of large datasets. By utilizing the available query parameters and understanding the response's meta information, you can navigate and retrieve data in manageable chunks.

If you have any questions or need further assistance regarding API paging, please don't hesitate to reach out to our support team.
