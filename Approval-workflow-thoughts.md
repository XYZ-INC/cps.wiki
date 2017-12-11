
Request engine is core for Request Management system for giving user access to applications in enterprise.

Access = User account + Roles + entitlements(aka individual permissions)

But based on individual organization policies, access for individual user needs to go through a approval system.

For approval system, a BPMN system is a great alternative. 

Choosing a BPMN product is good as it fits several criteria for use case mentioned. It is always great for a modularity of product to interact subsystem in plug and play model.

So lets think of requirements:

Tasklist:
1. For any request for access (account/role/entitlements), it needs to go through a approval process and each person doing approval needs to login in system and approve the request. All the approvals needs to come up in a table which lists all the approvals required from any approving user. This table will be called Tasklist.

2. On selecting any item in task list (i.e. approval), approval needs to see request details.

3. Approvar needs to see approvals required in queue. Approvar will see all approvals directly assigned or when he is part of group. Note: When any approval is part of group then approvar needs to claim the request and then approve or discard the request.

Technical:

1. BPMN system needs to be embedded in a custom web app.

2. BPMN system should be able to get payload and transfer payload to custom web app.

*payload=passing a data object to BPM system

3. BPMN system should use Authentication/Authorization of custom web app.

*Custom Web App = CPS (i.e. what we are building) 



