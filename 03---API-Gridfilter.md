# Gridfilter Usage

Gridfilters are used to constrain specific fields on a response. They are passed as HTTP query parameters and follow a specific format. 

## Filter Types and Conditions

Gridfilters support various filter types and conditions to constrain specific fields in the response. The following are the available filter types and their corresponding conditions:

- **empty**: Filters fields that are empty or null.
- **not_empty**: Filters fields that are not empty or null.

For the remaining filter types, the conditions depend on the field type specified in the `filterType` parameter:

- **text**: Used for text-based fields.
  - **in_set**: Filters text fields that match any value in the provided array.
  - **not_in_set**: Filters text fields that do not match any value in the provided array.
  - **contains**: Filters text fields that contain the specified value.
  - **equals**: Filters text fields that are equal to the specified value.
  - **endsWith**: Filters text fields that end with the specified value.
  - **startsWith**: Filters text fields that start with the specified value.
  - **notContains**: Filters text fields that do not contain the specified value.

- **number**: Used for numerical fields.
  - **in_set**: Filters numerical fields that match any value in the provided array.
  - **not_in_set**: Filters numerical fields that do not match any value in the provided array.
  - **inRange**: Filters numerical fields within the specified range.
  - **notEqual**: Filters numerical fields that are not equal to the specified value.

- **object_id**: Used for ObjectId fields.
  - **in_set**: Filters for ids (string values casted to ObjectIds) that match any value in the provided array.
  - **not_in_set**: Filters for ids (string values casted to ObjectIds) that do not match any value in the provided array.

- **date**: Used for date fields.
  - **inRange**: Filters date fields within the specified range.
  - **greaterThan**: Filters date fields that are greater than the specified value.
  - **lessThan**: Filters date fields that are less than the specified value.

- **datetime**: Used for datetime fields.
  - **inRange**: Filters datetime fields within the specified range.
  - **greaterThan**: Filters datetime fields that are greater than the specified value.
  - **lessThan**: Filters datetime fields that are less than the specified value.

- **bool**: Used for boolean (true/false) fields.
  - **equals**: Filters boolean fields that are equal to the specified value.


## Operator
The `operator` field determines how multiple conditions are combined.
- **AND**: Specifies that all conditions must be true for the filter to be applied.
- **OR**: Specifies that at least one condition must be true for the filter to be applied.

## Applying Gridfilters
To apply Gridfilters, you can include them as a query parameter in the API URL. Here's an example:
```url
/api/v4/tenants/TENANT_ID/inventories?gridfilter={"updated_at":{"filterType":"date","type":"greaterThan","dateFrom":"2022-12-31T12:00:00.000Z"}}
```

In this example, the `gridfilter` parameter is used to filter the `inventories` endpoint of the `TENANT_ID` tenant. The filter applied is based on the `updated_at` field, where the date is greater than "2022-12-31T12:00:00.000Z".

## Example with usage of different filter types and conditions:

```json
{
  "created_at": {
    "filterType": "date",
    "type": "inRange",
    "dateFrom": "2019-03-31",
    "dateTo": "2019-07-31"
  },
  "sign_in_count": {
    "condition1": {
      "filterType": "number",
      "type": "inRange",
      "filter": 0,
      "filterTo": 1000000
    },
    "condition2": {
      "filterType": "number",
      "type": "notEqual",
      "filter": "666.777"
    },
    "filterType": "number",
    "operator": "AND"
  },
  "email": {
    "condition1": {
      "filterType": "text",
      "type": "contains",
      "filter": "gmail.com"
    },
    "condition2": {
      "filterType": "text",
      "type": "equals",
      "filter": "tdouglas@domain.local"
    },
    "filterType": "text",
    "operator": "OR"
  },
  "first_name": {
    "condition1": {
      "filterType": "text",
      "type": "endsWith",
      "filter": "gan"
    },
    "condition2": {
      "filterType": "text",
      "type": "startsWith",
      "filter": "Te"
    },
    "filterType": "text",
    "operator": "AND"
  },
  "last_name": {
    "filterType": "text",
    "type": "notContains",
    "filter": "Brakus"
  },
  "active": {
    "filterType": "bool",
    "type": "equals",
    "filter": true
  }
}
```


Please note that the examples provided above are for illustrative purposes. You can customize the filter type, conditions, and operators based on your specific requirements.

If you have any questions or need further assistance, feel free to reach out to our support team.
