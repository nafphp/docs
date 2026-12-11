# Anonymous LDAP searches

Pending `naf/auth-ldap` **0.1.1** on Packagist. Add the following subsection to the
[LDAP guide](../pages/auth-ldap.md#configuring-the-connection) after release. Update the
connection requirements to list the base DN and point to this subsection for the search
credentials.

### Search without a service account

With `naf/auth-ldap` 0.1.1 or later, `NativeDirectory` can bind anonymously over LDAPS or
StartTLS to find a user's entry and check it again when restoring a session. The directory
must allow anonymous searches under `baseDn` using the configured username and subject
attributes and `allowedFilter`. The search must be able to read the stable subject attribute.

In the `ldap` section of `app/config.php` used by the provider registration below, explicitly
set both `ldap:bind_dn` and `ldap:bind_password` to empty strings.

```php-inline
'bind_dn' => '',
'bind_password' => '',
```

For service-account searches, set both values. `NativeDirectory` rejects a configuration
with only one value set. A user can sign in only when the directory accepts a bind with
their entry's DN and submitted password and the subject maps to a local account.

When verifying the integration, check that a linked account can sign in with the correct
password while an empty or incorrect password fails. Verify that session restoration works
with your directory's anonymous search permissions.
