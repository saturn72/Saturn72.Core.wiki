### User and Role Management
####Build in System Users
|Name|Description|Degree (numeric type)|
|---|---|---|
|**Guest**|Describes random application guest with no special (or any) permission. | 10|
|**User**|Describes First degree user with no special (or any) permission. |20|
|**Admin**| Describes First degree administrator with domain specific permission (tenant). This user cannot modify object outside the tenant it is associate with| 30|
|**Multi-tenant Admin**| Describes administrator for multi-domains (multi-tenants)| 40|


####Build in System Permissions
|Name|Description|
|---|---|
|**Backgraound task management permissions**| Crud on background permissions, Execute background tasks on demand|
|**User management permissions**|Crud on users, invite new users|
|**Email management permissions**| Crud on email object, send system emails on demand, receive system email|

