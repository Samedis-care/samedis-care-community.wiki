# API v4 Change Documentation
## Overview
API v4 incorporates all previous API versions (v1, v2, and v3) and introduces several changes in parameter naming conventions and request payload structure.

## Parameter Renaming
In the URL path and filters, the following parameters were renamed:

| Old Parameter Name | New Parameter Name |
| ------------------ | ------------------ |
| catalog            | device_model       |
| type_catalog       | device_type        |
| briefing           | training           |
| vendor             | manufacturer       |

Example URL:
``/api/v1/catalogs`` -> ``/api/v4/device_models``

Example filter:
``filter[vendor_id]`` -> ``filter[manufacturer_id]``

Please update your requests accordingly to avoid any errors.

## Changes to filter names
Previously, some filter parameters used the plural form, while others used the singular form. To improve consistency, all filters which support multiple values (separated by `,`) were pluralized.

List of filters for each endpoint:
| Endpoint | Filter Type |
|------|-------------|
| /api/v4/device_models | device_type_ids, manufacturer_ids |
| /api/v4/tenants/:tenant_id/device_models | scope, risk_level, device_type_ids, manufacturer_ids, team_ids, department_ids, device_location_ids |
| /api/v4/tenants/:tenant_id/training_reports | team_id, device_model_id |
| /api/v4/tenants/:tenant_id/inventories | status, no_medical_device, ownership, device_type_ids, manufacturer_ids |
| /api/v4/tenants/:tenant_id/dashboard_calendar | status |
| /api/v4/tenants/:tenant_id/departments | is_active |
| /api/v4/tenants/:tenant_id/training_matrix | staff_ids, team_ids, device_model_ids, inventory_team_ids, inventory_ids, department_ids, device_location_ids |
| /api/v4/tenants/:tenant_id/incidents | status |
| /api/v4/tenants/:tenant_id/teams | type, types |
| /api/v4/tenants/:tenant_id/manufacturers | with_public |
| /api/v4/tenants/:tenant_id/employee_briefings | status |
| /api/v4/tenants/:tenant_id/device_types | scope |
| /api/v4/tenants/:tenant_id/trainings | status |
| /api/v4/tenants/:tenant_id/device_models/:device_model_id/security_messages | status |
| /api/v4/tenants/:tenant_id/device_models/:device_model_id/trainings | status |
| /api/v4/tenants/:tenant_id/device_locations | is_active |
| /api/v4/tenants/:tenant_id/access_control/invites | is_valid |
| /api/v4/tenants/:tenant_id/training_devices | team_ids, device_location_ids, department_ids, has_briefings, risk_level |
| /api/v4/tenants/:tenant_id/staffs | team_ids, status, ident_user_id, briefed_device_model_ids |
| /api/v4/tenants/:tenant_id/mdm/contacts | contact_type, ident_user_id |
| /api/v4/tenants/:tenant_id/plans | with_custom |
| /api/v4/tenants/:tenant_id/inventories/:inventory_id/issues | issue_type, status |
| /api/v4/tenants/:tenant_id/supporter_incidents | status |
| /api/v4/tenants/:tenant_id/audit_reports | device_model_id |
| /api/v4/tenants/:tenant_id/issues | issue_type, status |
| /api/v4/tenants/:tenant_id/ima | consumable |
| /api/v4/tenants/:tenant_id/contacts | status, contact_types, ident_user_id |
| /api/v4/my/device_models | risk_level, device_type_ids, manufacturer_ids, team_ids, department_ids, device_location_ids, tenant_ids |
| /api/v4/my/departments | is_active |
| /api/v4/my/incidents | status |
| /api/v4/my/used_device_models | risk_level, device_type_ids, manufacturer_ids, team_ids, department_ids, device_location_ids, tenant_ids, has_training, has_training_type |
| /api/v4/my/trainings | status |
| /api/v4/my/device_locations | is_active |

Please update your API requests to use the new filter parameter names to avoid any errors.

## Request Payload Structure

All objects in a request body must now be contained in the `data` object. This change was made to standardize the request payload structure and improve consistency across API endpoints.

For example, a request body now looks like this:

```json
{
  "data": {
    "attribute1": "value1",
    "attribute2": "value2",
    ...
  }
}
```
Please ensure that all request bodies follow this structure to avoid any errors.

## Conclusion
These changes are designed to improve the consistency and usability of the API. Please ensure that all API requests are updated to reflect these changes. If you have any questions or concerns, don't hesitate to get in touch with our support team.