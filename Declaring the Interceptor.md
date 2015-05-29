In order to enable ColdBox security you must register the interceptor in your [ConfigurationCFC](http://wiki.coldbox.org/wiki/ConfigurationCFC.cfm):

```javascript
interceptors = [
	{class="coldbox.system.interceptors.SES"},
	{class="coldbox.system.interceptors.Security", name="ApplicationSecurity", properties={
		// Security properties go here.
	}}
];
```

> **IMPORTANT** If you are using SES or URL mappings in your application, make sure that you declare the security interceptor after the SES interceptor. Interceptors require order, so security needs for the URL to be translated first. 
