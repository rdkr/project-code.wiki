# Servers & Digital Ocean:


## How do servers work?
* On a base level, the server is what the website runs on. It manages the request from the incoming user (client), manages the website actions, and sends the information back to the user. 

* A server runs like any computer in that it has an operating system installed (ubuntu, debian, windows server). It has storage memory where the files needed to run the website (html, CSS style sheets, Javascript scripts) are kept and can be accessed 

* The service that runs on top of this to actually run the website is called the web server. There are many types of web server software like Apache or NGINX. 

* The web server software controls how users access hosted files and how these are delivered. At its most basic this is just an HTTP server which will understand the request it receives via HTTP and sends the requested documents back via HTTP. 

## Web server software:

* A static web server will just receive a request and send a document with no changes. This is basically just a HTTP server as all it does is understand HTTP. It will not be able to update documents, or remember any user inputs like passwords, just the get request. If it is not able to deliver the requested file (for example, if the URL is incorrect or file is not present) it will return a 404 error. 

* A dynamic web server will receive a request and update the hosted file. For example it may fill in a HTML template with data pulled from a database. 

* The extra actions of the dynamic web server means that the web server software will need to have additional functionality on top of just HTTP.  This includes things like an application server or database. Most large websites work by dynamically pulling content from a database, formatting it, and then inserting it into a HTML template to return to the user. This work will be done via an application server or ‘web application’ that runs some form of code to generate what is needed. (note: probably would be better to just return data in a format like JSON for client side processing)

* A web server will determine how to manage different URLs based on pattern matching rules defined in its configuration.