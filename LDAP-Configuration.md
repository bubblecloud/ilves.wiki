1. Login with administrator credentials.
2. Navigate to 'Configuration' -> 'Directories'.
3. Push 'Add' button.
4. Configure LDAP connection details:
  * LDAP Address (127.0.0.1)
  * LDAP Port (389)
  * LDAP Login DN (uid=admin,ou=system) 
  * LDAP Login Password
  * LDAP User Email Attribute (sn)
  * LDAP User search Base DN (ou=users,ou=system)
  * LDAP Group search Base DN (ou=groups,ou=system)
  * Remote-Local Group Mapping (Administrators=administrator,Users=user)
  * Required Remote Group (Administrators)
  * Sub Net White List (127.0.0.1/32,192.168.0.1/32)
5. Check Enabled.
6. Push 'Save' button.