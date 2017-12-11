User Creation

- When user is created, by default user should get assigned to certain groups in system. Criteria is as follows: 

1. User should get assigned to CPS Users group. CPS user is low level group which all users should get into system.

2. User should get assigned to groups based on following policies:

a. User should get access to all groups based on group application policy.

b. User should get access to groups based on User attribute like:

- User Type (Employee/Vendor/Temp etc)

- Organization/Department/Sub entity

- attribute level (e.g. user region belonging to geography like India/US/APAC etc)

3. Custom group policy (Plugin based). This will be derived from customization's on groups. 