# Gridfilter Usage

Gridfilters are used to constrain specific fields on a response. They are passed as HTTP query parameters and follow a specific format. 

## Filter Types and Conditions

Gridfilters support various filter types and conditions to constrain specific fields in the response.
The following are the available filter types and their corresponding conditions:

- **empty**: As `type` to filter fields that are empty or null (only `filterType` is required in conjunction but no value).
- **notEmpty**: As `type` to filter fields that are not empty or null (only `filterType` is required in conjunction but no value).

For the remaining filter types, the conditions depend on the field type specified in the `filterType` parameter:

- **text**: Used for text-based fields. Value provided as `filter`. With any of these `type` options:
  - **inSet**: Filters text fields that match any value in the provided array (case-sensitive).
  - **notInSet**: Filters text fields that do not match any value in the provided array (case-sensitive).
  - **contains**: Filters text fields that contain the specified value (case-insensitive).
  - **matches**: Filters text fields that are matching the specified value (case-insensitive).
  - **not_matches**: Filters text fields that are not matching the specified value (case-insensitive).
  - **equals**: Filters text fields that are equal to the specified value (case-sensitive).
  - **notEqual**: Filters text fields that are not equal to the specified value (case-sensitive).
  - **endsWith**: Filters text fields that end with the specified value (case-insensitive).
  - **startsWith**: Filters text fields that start with the specified value (case-insensitive).
  - **notContains**: Filters text fields that do not contain the specified value (case-insensitive).
  - **empty**: Filters for text fields that are empty.
  - **notEmpty**: Filters for text fields that are not empty.

- **number**: Used for numerical fields. Values provided as `filter` and optional `filterTo`. With any of these `type` options:
  - **inSet**: Filters numerical fields that match any value in the provided array.
  - **notInSet**: Filters numerical fields that do not match any value in the provided array.
  - **inRange**: Filters numerical fields within the specified range (requires both `filter` and `filterTo`).
  - **equals**: Filters numerical fields that are equal to the specified value.
  - **notEqual**: Filters numerical fields that are not equal to the specified value.
  - **lessThan**: Filters numerical fields that are lower as the specified value.
  - **lessThanOrEqual**: Filters numerical fields that are lower or equal to the specified value.
  - **greaterThan**: Filters numerical fields that are greater as the specified value.
  - **greaterThanOrEqual**: Filters numerical fields that are greater or equal to the specified value.

- **object_id**: Used for ObjectId fields. Value provided as `filter`. With any of these `type` options:
  - **inSet**: Filters for ids that match any value in the provided array.
  - **notInSet**: Filters for ids that do not match any value in the provided array.
  - **equals**: Filters for ids that are equal to the specified value.
  - **notEqual**: Filters for ids that are equal to the specified value.
  - **empty**: Filters for ids that are empty.
  - **notEmpty**: Filters for ids that are not empty.

- **date**: Used for date fields. UTC value provided as `dateFrom` and optional `dateTo` (will accept timestamps but will automatically convert them to beginning or end of the day to allow filtering on datetime fields). With any of these `type` options:
  - **equals**: Filters date fields to be on the same day (within start and end of day when applied to datetime values).
  - **notEqual**: Filters date fields to be not on the same day (within start and end of day when applied to datetime values).
  - **inRange**: Filters date fields within the specified range (requires both `dateFrom` and `dateTo`).
  - **greaterThan**: Filters date fields that are greater than the specified value.
  - **lessThan**: Filters date fields that are less than the specified value.

- **datetime**: Used for datetime fields. UTC value provided as `dateTimeFrom` and optional `dateTimeTo`. With any of these `type` options:
  - **equals**: Filters datetime fields to be on this exact date and time.
  - **notEqual**: Filters datetime fields to be not on this exact date and time.
  - **inRange**: Filters datetime fields within the specified range (requires both `dateTimeFrom` and `dateTimeTo`).
  - **greaterThan**: Filters datetime fields that are greater than the specified value.
  - **lessThan**: Filters datetime fields that are less than the specified value.

- **bool**: Used for boolean (true/false) fields. Value provided as `filter`. With any of these `type` options:
  - **equals**: Filters boolean fields that are equal to the specified value.
  - **notEquals**: Filters boolean fields that are not equal to the specified value.
  - **beforeToday**: Filters date/datetime fields with a boolean expression to be before today.
  - **afterToday**: Filters date/datetime fields with a boolean expression to be after today.
  - **beforeNow**: Filters datetime fields with a boolean expression to be before now.
  - **afterNow**: Filters datetime fields with a boolean expression to be after now.

## Operator
The `operator` field determines how multiple conditions are combined.
- **AND**: Specifies that all conditions must be true for the filter to be applied.
- **OR**: Specifies that at least one condition must be true for the filter to be applied.

## Applying Gridfilters
To apply Gridfilters, you can include them as a query parameter in the API URL. Here's an example:
```url
/api/v4/tenants/TENANT_ID/inventories?gridfilter={"updated_at":{"filterType":"date","type":"greaterThan","dateFrom":"2022-12-31T12:00:00.000Z"}}
```

In this example, the `gridfilter` parameter is used to filter the `inventories` endpoint of the `TENANT_ID` tenant. The filter applied is based on the `updated_at` field, where the date is greater than "2022-12-31T00:00:00.000Z" and lesser than "2022-12-31T23:59:59.000Z" (note the auto adjustment of the timestamp).

To do the same with time precision use the **dateTime** filterType instead:
```url
/api/v4/tenants/TENANT_ID/inventories?gridfilter={"updated_at":{"filterType":"dateTime","type":"greaterThan","dateTimeFrom":"2022-12-31T08:30:00.000Z"}}
```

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
