# Custom security role
In cases when you don't want to use the Admin role you can create a custom security role, which we recommend doing.

In order to create a custom security role in ConnectWise PSA navigate to System> Security Roles and grant the permissions described below.

After creating a security role with relevant permissions assign this security role to the integration user [API Member](Getting-Started.md#create-your-api-member).  

*Note: An additional Manage license is NOT required to have an API Member assigned with a Security Role.*

## Role Permissions
| Group | Name | Add Level | Edit Level | Delete Level | Inquire Level|
|---|---|---|---|---|---|
|Companies|Company Maintenance| All | All| None | All|
|Companies| Contacts| All | All| None | All|
|Finance | Accounting Interface| All | All| None | All|
|Finance | Invoicing | All | All| None | All|
|Procurement | Inventory Adjustments | All | All| None | All|
|Procurement | Product Catalog | All | All| None | All|
|Procurement | Products | All | All| None | All|
|Procurement | Purchase Orders | None | None| None | All|
|System | Member Maintenance | None | None| None | All|
|System | Table Setup | None | None| None | All|
|Time & Expense | Expense Report Entry | None | None| None | All|
|Time & Expense | Time Entry | None | None| None | All|

*These are the required permissions for the standard templates, additional permissions may be required for additional endpoints.