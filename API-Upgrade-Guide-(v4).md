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
| File | Filter Type |
|------|-------------|
| ./device_models_controller.rb | device_type_ids, manufacturer_ids |
| ./tenants/device_models_controller.rb | scope, risk_level, device_type_ids, manufacturer_ids, team_ids, department_ids, device_location_ids |
| ./tenants/training_reports_controller.rb | team_id, device_model_id |
| ./tenants/inventories_controller.rb | status, no_medical_device, ownership, device_type_ids, manufacturer_ids |
| ./tenants/dashboard_calendar_controller.rb | status |
| ./tenants/departments_controller.rb | is_active |
| ./tenants/training_matrix_controller.rb | staff_ids, team_ids, device_model_ids, inventory_team_ids, inventory_ids, department_ids, device_location_ids |
| ./tenants/incidents_controller.rb | status |
| ./tenants/teams_controller.rb | type, types |
| ./tenants/manufacturers_controller.rb | with_public |
| ./tenants/employee_briefings_controller.rb | status |
| ./tenants/device_types_controller.rb | scope |
| ./tenants/trainings_controller.rb | status |
| ./tenants/device_models/security_messages_controller.rb | status |
| ./tenants/device_models/trainings_controller.rb | status |
| ./tenants/device_locations_controller.rb | is_active |
| ./tenants/access_control/invites_controller.rb | is_valid |
| ./tenants/training_devices_controller.rb | team_ids, device_location_ids, department_ids, has_briefings, risk_level |
| ./tenants/staffs_controller.rb | team_ids, status, ident_user_id, briefed_device_model_ids |
| ./tenants/mdm/contacts_controller.rb | contact_type, ident_user_id |
| ./tenants/plans_controller.rb | with_custom |
| ./tenants/inventories/issues_controller.rb | issue_type, status |
| ./tenants/supporter_incidents_controller.rb | status |
| ./tenants/audit_reports_controller.rb | device_model_id |
| ./tenants/issues_controller.rb | issue_type, status |
| ./tenants/ima_controller.rb | consumable |
| ./tenants/contacts_controller.rb | status, contact_types, ident_user_id |
| ./my/device_models_controller.rb | risk_level, device_type_ids, manufacturer_ids, team_ids, department_ids, device_location_ids, tenant_ids |
| ./my/departments_controller.rb | is_active |
| ./my/incidents_controller.rb | status |
| ./my/used_device_models_controller.rb | risk_level, device_type_ids, manufacturer_ids, team_ids, department_ids, device_location_ids, tenant_ids, has_training, has_training_type |
| ./my/trainings_controller.rb | status |
| ./my/device_locations_controller.rb | is_active |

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