As you can see from the sample, the first rule has the following elements

```xml
<match>event</match>
```

So it will match the icoming event.

```xml
<whitelist>user\.login,user\.logout,^main.*</whitelist>
```

This means that the following events will not be verified for security: user.login, user.logout and any event that starts with main will be let through, if they match the secure list pattern.

```xml
<securelist>^user\..*, ^admin</securelist>
```

This means that any event that starts with the word user. will be secured and anything that starts with the word admin will also be secured, unless the incoming event matches a pattern in the whitelist element.

```xml
<roles>admin</roles>
```

This means that only a user with admin role will be allowed to visit the securelist events.

```xml
<permissions>read,write</permissions>
```

This probably means that I am doing my own security validation and apart from having the user have a role of admin, he/she must also have the read and write permissions. My own validator will validate this logic.

```xml
<redirect>user.login</redirect>
```

Then if it does not validate it will use this redirect element to relocate via `setNextEvent()``