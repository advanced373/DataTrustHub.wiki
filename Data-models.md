**User**: id, org_id, name, e-mail, password (could have multiple clearances) <br/>
**Organization**: id, name <br/>
**Policy**: id, name, data, org_id <br/>
**Clearance**: id, name, policy_id, user_id <br/>
**DataItem**: id, name, size, content, owner_user_id, security_marking <br/>
**Audit_Log**: id, user_id, event_type, details <br/>
 
 