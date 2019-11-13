Sending form data is important and it's also important to know what happens to data when a form is submitted.

The "form" element defines how the data will be sent. 
The two most important attributes are action and method.
____________________________________________________________________________________

How is data sent (on client side):

(1)  The action attribute - defines where the data gets sent.
     e.g. <form action="/somewhere_else">
(2)  The method attribute - his attribute defines how data is sent.
     (a) The GET method - used by the browser to ask the server to send back a given resource.
     (b) The POST method - this is what the browser uses to talk to the server.

Retrieving data (on server side):
*  The server receives a string that will be parsed in order to get the data as a list of key/value pairs.
____________________________________________________________________________________

Every-time data is sent somewhere security is always a concern.  Server attacks usually target HTML forms.  Problems usually come from how servers handle data.

Some common types of attacks:

(1)  Cross-Site Scripting (XSS) and Cross-Site Request Forgery (CSRF) occurs when you display data sent by a user back to the user or to another user.
(2)  SQL injection -  Perform actions on a database used by the target web site.  Terrible consequences can occur from data loss complete control of a whole website infrastructure.

* Always check data coming from your server.
* Limit data to what's necessary.