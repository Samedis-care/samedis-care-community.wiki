At Samedis.care, records are primarily identified by a unique `id` in the BSON ObjectId format. However, for seamless data synchronization of various entities such as Inventories, Employees, Tasks, Support Requests, or Security Messages, our API supports an additional field named `external_id`. This field allows you to assign a custom, unique identifier (up to 50 characters) to any record.

Utilizing the `external_id` field eliminates the necessity of storing Samedis.care's `id` for local operations, facilitating smoother synchronization with your in-house system.

#### Implementation

To implement synchronization, replace the `id` value in the REST endpoint URL with the pattern `via/external_id/123456`, where `123456` represents the unique identifier in your local database.

### Example

Let's consider the synchronization of Employee data. To create a new employee, perform a `POST` request to the endpoint `https://sync.samedis.care/api/v4/tenants/your-tenant-id/staffs`. Below is an example payload:

```json
{
  "data": {
    "first_name": "Markus",
    "last_name": "Muster",
    "joined": "2017-11-28",
    "employee_no": "MA1234",
    "email": "markus.muster@domain.local",
    "external_id": "123456"
  }
}
```

Once created, subsequent operations such as reading, updating, or deleting can be performed using any of the following URLs:

- Regular `id`: `https://sync.samedis.care/api/v4/tenants/your-tenant-id/staffs/65f31ccdf1ca9e5c6d887808`
- Employee number: `https://sync.samedis.care/api/v4/tenants/your-tenant-id/staffs/via/employee_no/MA1234`
- Email address: `https://sync.samedis.care/api/v4/tenants/your-tenant-id/staffs/via/email/markus.muster@domain.local`
- Custom `external_id`: `https://sync.samedis.care/api/v4/tenants/your-tenant-id/staffs/via/external_id/123456`

### Further information can be found at

- [API Documentation: Contacts & Employees](https://sync.samedis.care/api-docs/v4/public/index.html#?route=get-/api/v4/tenants/-tenant_id-/staffs/-id-)
- [API Documentation: Device Data](https://sync.samedis.care/api-docs/v4/public/index.html#?route=get-/api/v4/tenants/-tenant_id-/inventories/-id-)
- [API Documentation: Requests](https://sync.samedis.care/api-docs/v4/public/index.html#?route=get-/api/v4/tenants/-tenant_id-/incidents/-id-)
- [API Documentation: Tasks](https://sync.samedis.care/api-docs/v4/public/index.html#?route=get-/api/v4/tenants/-tenant_id-/issues/-id-)
