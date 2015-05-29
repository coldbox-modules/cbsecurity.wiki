This interceptor will try to use ColdFusion's *cflogin + cfloginuser* authentication by default. However, if you are using your own authentication mechanisms you can still use this interceptor by implementing a Security Validator Object (See next section). Below we can see a sample on how to use the cflogin tag:

Example:

```javascript
<cflogin>
	
	Your login logic here
	
	<---  Log in the user with appropriate credentials --->
	<cfloginuser name="name" password="password" roles="ROLES HERE">
</cflogin>

<---  Some Real sample --->
<cflogin>
	<cfif getUserService().authenticate(rc.username,rc.password)>
		<cfloginuser name="#rc.username#" password="#rc.password#" roles="#getUserService().getRoles(rc.username)#" />
	</cfif>
</cflogin>
```

For more information about *cflogin, cfloginuser and cflogout*, please visit the Adobe ColdFusion Live Docs at http://www.adobe.com/go/livedocs_cf8docs_cfml_reference.