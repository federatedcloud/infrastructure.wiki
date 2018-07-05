## Register Globus Auth Client
1. Go to https://developer.globus.org. Click on "Register your app with Globus".
2. Add a new project and app using the following parameters:
    * Scopes: "openid email profile"
    * Redirects: `https://<cloud controller public IP>:5000/v3/auth/OS-FEDERATION/identity_providers/globus/protocols/openidc/websso/redirect`
    * Native App: leave **unchecked**
3. After the app is created, generate a client secret using the "Generate New Client Secret" button. Note down the client ID and client secret.

### Globus Auth Documentation
* [Globus Auth API Documentation](https://docs.globus.org/api/auth/)

## Configure Horizon 

## Configure Keystone

