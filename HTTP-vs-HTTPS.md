# HTTP vs HTTPS
This article is intended to provide basic understanding and differentiation between HTTP and HTTPS.
Generally we use two protocols to communicate between client and server over internet.

HTTP & HTTPS

HTTP doesn’t incorporate any security over outgoing and incoming request and response. It's like sending plain text over internet.
That means any third party can interfere our message. Though it uses encoding techniques like UTF-8 etc. but it can be easily decoded. 
Example: Non secured information provider website like wiki, Google search etc. use it.

On the other hand, HTTPS provide transport level security along with message level security.
Normally it creates a secure session between client and server and transfer request and response message through it in an encrypted format.
More on HTTPS:
HTTPS uses SSL (secure socket layer) certificates to provide security between client and server communication.

In simple language, using certificates means your client knows on which server it's sending data and server knows from which client data is being received. So that it cannot be tampered in between by any third person.
HTTPS always required client side authentication at least. It doesn't matter that you provide it by exporting server certificate or by using self-signed certificate. Depends on your server configuration whether it allows without client authenticated request or not.

You can configure your HTTPS communication in two ways at server side.
1.  without client authentication
2.   with client authentication
In first approach client don’t have to authenticate itself to server. Only client needs to know, where it's sending data by exporting server certificate or by using self-signed certificate, if server certificate is not available.
It ensures only transport level security
Example: Normally webmail services and other social website use this technique to secure user's personal information, username, password etc.
In second approach you need to exchange SSL certificates between client and server. Without authentication between both, communication is not possible.
These certificates are generated and provided by some authentic vendors. You can also create these certificates at client and server application if it allows.
It also ensures message level security if you use digitally signed certificates along with transport level security.
This is the most secured way to communicate over internet. Normally all bank website use this technique.
Note: You can search more on SSL certificates and their use in a particular tool over internet. It’s just a basic understanding.
