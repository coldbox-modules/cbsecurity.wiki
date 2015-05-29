The following are properties used when the source of the rules is model or coming from a model object

| Property | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| rulesModel | string | true if rulesSource = model | --- | The model object name that has the rules |
| rulesModelMethod | string | true if rulesSource = model | --- | The method in the model object, that will be called and return a query of rules |
| rulesModelArgs | string | false | --- | A comma-delimited list of arguments to send into the model's method. This is an optional argument and if not set, the method will be called with no arguments |

```javascript
interceptors = [
	{class="coldbox.system.interceptors.SES"},
	{class="coldbox.system.interceptors.Security", name="ApplicationSecurity", properties={
		useRegex = true, rulesSource = "model", validatorModel = "SecurityService",
		rulesModel = "SecurityService", rulesModelMethod = "getRules"
	}}
];
```

