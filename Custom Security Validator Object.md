A security validator object is a simple cfc that implements the following function:

```javascript
boolean userValidator(rule:struct, messagebox:coldbox.system.plugins.MessageBox,controller:coldbox.system.Controller)
```

This function must return a boolean variable and it must validate a user according to the rule that just ran by testing the fields that get sent in as a rule. Where this method exists is up to you. The method also receives a reference to the MessageBox plugin so you can set messages or anything you like for display purposes if the security fails. It will also receive a reference to the current ColdBox controller. You can use the controller to call other plugins, persist keys, or anything you like (please see the controller API). The important note here is that the rule structure contains all the elements/columns you defined in your xml or query. Below is a real life example:

```javascript
<---  User Validator for security --->
<cffunction name="userValidator" access="public" returntype="boolean" output="false" hint="Verifies that the user is in any permission">
	<---************************************************************** --->
	<cfargument name="rule" 	required="true" type="struct"   hint="The rule to verify">
	<cfargument name="messagebox" type="any" required="true" hint="The ColdBox messagebox plugin. You can use to set a redirection message"/>
	<cfargument name="controller" type="any" required="true" hint="The coldbox controller" />
	<---************************************************************** --->
	<---  Local call to get the user object from the session --->
	<cfset var oUser = getUserSession()>
	<---  The results boolean variable I will return --->
	<cfset var results = false>
	<---  The permission I am checkin --->
	<cfset var thisPermission = "">
			
	<---  Authorized Check, if true, then see if user is valid. This column is an additional column in my query --->
	<cfif arguments.rule['authorize_check'] and oUser.getisAuthorized()>
		<---  I first check if the user is authorized or not if set in the db rules --->
		<cfset results = true>
	</cfif>
	
	<---  Loop Over Permissions to see if my user is in any of them. --->
	<cfloop list="#arguments.rule['permissions']#" index="thisPermission">
	
		<---  My user object has a method called check permission that I call with a permission to validate --->
		<cfif oUser.checkPermission( thisPermission ) >
			<---  This permission existed, I only need one to match as per my business logic, so let's return and move on --->
			<cfset results = true>
			<cfbreak>
		</cfif>
	</cfloop>
	
	<---  Messagebox will be set with a custom message --->
	<cfif not results>
		<cfset arguments.messagebox.setMessage("warning","You are not authorized to view this page.")>
	</cfif>	
	
	<---  I now return whether the user can view the incoming rule or not --->
	<cfreturn results>
</cffunction>
```