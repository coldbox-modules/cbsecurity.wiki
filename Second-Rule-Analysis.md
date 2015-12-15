The second rule has the following elements:

```javascript
<match>event</match>
```
So it will match the icoming event.
```javascript
<whitelist></whitelist>
```
No white listed events are defined.
```javascript
<securelist>^moderator</securelist>
```
This means that any event that starts with the word moderator will be secured and validated against the user's credentials.
```javascript
<roles>admin,moderator</roles>
```
This means that users with roles of admin and moderator can execute events that are in the securelist.
```javascript
<permissions>read</permissions>
```
This probably means that I am doing my own security validation and apart from having the user have a role of admin or moderator, he/she must also have the read permission. My own validator will validate this logic.
```javascript
<redirect>user.login</redirect>
```

Then if it does not validate it will use this redirect element to relocate via `setNextEvent()`
