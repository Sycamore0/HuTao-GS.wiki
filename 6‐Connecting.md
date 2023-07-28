# Method 1: Fiddler ##

* Download [Fiddler Classic](https://www.telerik.com/download/fiddler)
* Open Fiddler and go ```tools -> options -> https and Open Capture Https Connect then also open decrypt https traffic and Ignore server certificate errors then click Save Script```
* Then click ok
* Go to Fiddler Script then paste the script below into Fiddler Script

[Fiddler Script](https://hastebin.com/uzexudoyeq.js)

# Method 2: DNS (Recommended) ##
## Steps
* Press Win+R
* Type ```ncpa.cpl```
* Press enter
* Right click on your network adapter
* Select Properties
* Inside This connection uses the following items select (TCP/IPv4) or (TCP/IPv6) depending on what you are using
* Click Properties
* Select Use the following dns server addresses
* Type the ip address in hostIp of ```config.json``` or ```127.0.0.1``` if hosting locally
* Press OK
* (Optional but recommended) Run ```ipconfig /flushdns```
* Have Fun!

>Remember to switch back to Obtain dns server address automatically after you are done playing.

## Install SSL Certificate ##

* Start the server
* Wait until certificates are generated
* Goto directory in ```sslDir``` of ```config.json``` or ```./ssl``` if you haven't changed it
* Open ```ca.crt```
* Click Install Certificate
* Select Local Machine
* Click Next
* Click Yes if a prompt popped up
* Select Place all certificates in the following store
* Click Browse
* Select Trusted Root Certification Authorities
* Click OK
* Click Next
* Click Finish