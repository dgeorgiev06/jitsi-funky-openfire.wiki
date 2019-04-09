Setting up your own CA to sign your SSL certificate requests is pretty cool.  The steps are:

make sure you have openssl on your machine

cd to /usr/local/openfire/resources/security

Create your own Certificate Authority as discussed here: https://deliciousbrains.com/ssl-certificate-authority-for-local-https-development/

get the script from https://gist.github.com/polevaultweb/c83ac276f51a523a80d8e7f9a61afad0 and make appropriate adjustments. in the alt_names section of the script i have:

DNS.1 = $DOMAIN
DNS.2 = pubsub.$DOMAIN
DNS.3 = conference.$DOMAIN
DNS.4 = focus.$DOMAIN
DNS.5 = jitsi-videobridge.$DOMAIN
DNS.6 = proxy.$DOMAIN

Running the script will create a a server certificate signed by your own CA. Now you will need to load the server certificate in openfire.

One way you can do this is by going to openfire's admin screen. Go to TLS/SSL Certificates and click on the manage store contents link for identity store.

Delete all certificates if any. Click on "imported here" and paste the private key and certificate you created running the script from the above link

add the root CA certificte ( myCA.crt ) to keychain access under system ( this is macOS specific ) so that the system can trust certificates signed by your. 

open each certificate by double clicking on it in keychain access

expand the trust section and select "Always trust" in the "When using this certificate" dropdown
And to make sure the ios device recognizes your CA do the following:

You need to install the root certificate on you phone:

Email myCA.crt to yourself. Open the email in iPhone and install the certificate by clicking on the attachment

Go to settings -> general -> about -> certificate trust settings. Switch on the entry of the certificate you just installed