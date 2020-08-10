## Information

### Realms
- LDAP : External users without password
- LOCAL : Users which are only in the local database
- MEMORY : Demoted user state

### Roles 
- DEFAULT
- ADMIN
- SERVICES

### Password
Currently only bcrypt is used as hash algorithm. 
The password must contain....

### Settings
All user in all realms have their own settings. 

## Editing
The `user-controller` is responsible for editing users. 

## Other
**Expiration**:

The expiration time is set to 6 month by default but can be set to any valid date (without exact time).
Expiration time is only available for users in the `LOCAL` realm.

Example JSON entry:
```
{
  [...]
  "expirationTime": "2020-08-10"
}
```
Summary:
- Is null when non-admin users invokes the query
- Can be set to null through edit, leads to no expiration time
- When set to null during creation, the account expires in 6 month
- only for `@LOCAL` users