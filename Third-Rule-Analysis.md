The third rule has the following elements:

```javascript
<match>URL</match>
```
So it will match the incoming URL pattern after the domain name and application location.
```javascript
<whitelist></whitelist>
```
No white listed events are defined.
```javascript
<securelist>/secured.*</securelist>
```
It will secure any incoming URI that starts with /secured
```javascript
<roles>admin,paid_subscriber</roles>
```
This means that users with roles of admin and paid_subscriber can visit URLs with /secured in them
```javascript
<permissions></permissions>
```
No permissions
```javascript
<redirect>user.pay</redirect>
```
Then if it does not validate it will use this redirect element to relocate via `setNextEvent()`