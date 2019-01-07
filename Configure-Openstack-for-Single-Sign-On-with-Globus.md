## Register Globus Auth Client
1. Go to https://developers.globus.org. Click on "Register your app with Globus".
1. Add a new project and app using the following parameters:
    * Scopes: "openid email profile"
    * Redirects: `https://<cloud controller public host name>:<keystone port>/v3/auth/OS-FEDERATION/identity_providers/globus/protocols/openidc/websso/redirect`
        * The default <keystone port> is 5000. Aristotle clouds are encouraged to run keystone on port 8770 because port 5000 is blocked by many ISPs. 
    * Native App: leave **unchecked**
1. After the app is created, generate a client secret using the "Generate New Client Secret" button. Note down the client ID and client secret.

### Globus Auth Documentation
* [Globus Auth API Documentation](https://docs.globus.org/api/auth/)

## Configure Horizon 
1. Add the following lines to `/etc/openstack-dashboard/local_settings`:
   ```
   WEBSSO_ENABLED = True
   
   WEBSSO_CHOICES = (
       ("credentials", _("Keystone Credentials")),
       ("globus", _("Globus Auth")),
   )
   
   WEBSSO_IDP_MAPPING = {
       "credentials": ("credentials", "password"),
       "globus": ("globus", "openidc"),
   }
   ``` 
1. Restart Horizon for change to take affect:
   ```
   systemctl restart httpd
   ```

## Configure Keystone
1. Configure Keystone to:
   1. run as an apache WSGI web app, and
   1. SSL is enabled because Globus Auth requires SSL for redirect URI. 
1. Create a `globus` domain:
   ```
   openstack domain create globus
   ```
1. Insert the following lines in `/etc/httpd/conf.d/10-keystone_wsgi_main.conf`:
   ```
   LoadModule auth_openidc_module modules/mod_auth_openidc.so
   OIDCClaimPrefix "OIDC-"
   OIDCResponseType "code"
   OIDCScope "openid email profile"
   OIDCProviderMetadataURL "https://auth.globus.org/.well-known/openid-configuration"
   OIDCClientID "<Globus Auth Client ID>"
   OIDCClientSecret "<Globus Auth Client Secret>"
   OIDCCryptoPassphrase "<random string>"
   
   OIDCRedirectURI "https://<cloud controller public host name>:5000/v3/OS-FEDERATION/identity_providers/globus/protocols/openidc/auth/redirect"
   <LocationMatch /v3/OS-FEDERATION/identity_providers/.*?/protocols/openidc/auth>
       AuthType "openid-connect"
       Require valid-user
   </LocationMatch>
   
   OIDCRedirectURI "https://<cloud controller public host name>:5000/v3/auth/OS-FEDERATION/identity_providers/globus/protocols/openidc/websso/redirect"
   <LocationMatch /v3/auth/OS-FEDERATION/identity_providers/.*?/protocols/openidc/websso>
       AuthType "openid-connect"
       Require valid-user
   </LocationMatch>
   ```
1. Insert the following lines in `/etc/keystone/keystone.conf`:
   ```
   [auth]
   methods = password,token,openidc
   openidc=keystone.auth.plugins.mapped.Mapped
   
   [federation]
   remote_id_attribute = HTTP_OIDC_ISS
   federated_domain_name = globus
   trusted_dashboard=https://<cloud controller public host name>/dashboard/auth/websso/
   ```
1. Restart Keystone for changes to take affect.
   ```
   systemctl restart httpd
   ```
1. Finish setting up federated login:
   ```
   openstack identity provider create --remote-id https://auth.globus.org --domain globus globus
   openstack mapping create --rules <mapping file> aristotle-mapping
   openstack federation protocol create --identity-provider globus --mapping aristotle-mapping openidc
   ```
   Here's a sample mapping file:
   ```
   [
      {
         "local": [
            {
               "user": {
                  "name": "{0}",
                  "domain": {
                     "name": "globus"
                  }
                },
               "group": {
                  "name": "<aristotle project>",
                  "domain": {
                      "name": "<aristotle project domain>"
                  }
               }
            }
         ],
         "remote": [
            {
               "type": "OIDC-email"
            },
            {
               "type": "OIDC-sub",
               "any_one_of": [
                    "<globus sub of user 1>",
                    "<globus sub of user 2>",
                    :
                    :
               ] 
            }
         ]
      }
   ]
   ```

