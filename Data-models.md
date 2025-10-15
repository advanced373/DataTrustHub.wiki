**User**: id, org_id, name, e-mail, password (could have multiple clearances)
**Organization**: id, name
**Policy**: id, name, data, org_id
**Clearance**: id, name, policy_id, user_id
**DataItem**: id, name, size, content, owner_user_id, security_marking
**Audit_Log**: id, user_id, event_type, details
 
 