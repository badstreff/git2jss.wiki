Example: Setting up Ping Federate (PF) to use with Jenkins
----------------

1. Create a new connection in PingFederate 
  * Do not select a template
2. Under Connection Type Select **Browser SSO Profiles**
  * Protocol: Saml 2.0
  * <insert image here>
3. The Next section will be connection settings you can leave this as default


# Git2JSS has a few flags.

`--url` - Your JamfPro's domain. This includes https and the port.   

> E.G.    
> --url https://your.jss.com:8443
 
`--username` - A username to login and make changes.    
> E.G.   
> --username jsmith

`--password` - The password for the user above
> E.G.  
> --password git2jss  

`--limit` -  This sets a limit on the amount of connections git2jss can make to your JamfPro per a minute   
> E.G.   
> --limit 10

`--verbose` - Provides a verbose output of git2jss, useful for debugging.   
_This Flag does not require a value._

`--do_not_verify_ssl` - Disables SSL verification on git2jss. This is useful for self signed environments or environments where you are the CA. By default git2jss verifies ssl.  
_This Flag does not require a value_ 

`--update_all` - to upload all resources in ./extension_attributes and ./scripts
_This Flag does not require a value_ 

`--ovewrite` Overwrites all scripts and EA's
_This Flag does not require a value_ 

``--jenkins``` write to a Jenkins file:jenkins.properties with $scripts and $eas and compare $GIT_PREVIOUS_COMMIT with $GIT_COMMIT
