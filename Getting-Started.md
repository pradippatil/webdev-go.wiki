<!-- TOC -->

- [Web development](#web-development)
- [Web applications](#web-applications)
- [Using _Go_ to develop web applications](#using-_go_-to-develop-web-applications)
- [HTTP](#http)
- [CGI and SSI](#cgi-and-ssi)
- [HTTP Request](#http-request)
    - [Request methods](#request-methods)
    - [Idempotent and Safe request methods](#idempotent-and-safe-request-methods)
    - [Browser support for request methods](#browser-support-for-request-methods)
    - [Request headers](#request-headers)
- [HTTP Response](#http-response)
    - [Response status codes](#response-status-codes)
    - [Response headers](#response-headers)
- [HTML](#html)
- [URI](#uri)
- [HTTP/2](#http2)
- [MVC](#mvc)
- [First web app using Go](#first-web-app-using-go)

<!-- /TOC -->


### Web development
_From Wikipedia_:

>Web development is a broad term for the work involved in developing a web site for the Internet (World Wide Web) or an intranet (a private network). Web development can range from developing the simplest static single page of plain text to the most complex web-based internet applications, electronic businesses, and social network services. A more comprehensive list of tasks to which web development commonly refers, may include web engineering, web design, web content development, client liaison, client-side/server-side scripting, web server and network security configuration, and e-commerce development. 

"Web development" usually refers to the main non-design aspects of building **web applications** i.e. writing markup and coding. 

### Web applications
TODO

### Using _Go_ to develop web applications
TODO
  - Scalable
      - Horizontal scaling
      - Vertical scaling
  - Modular
  - Maintainable
  - High-performance

### HTTP
>HTTP is a stateless, text-based, request-response protocol that uses the client-server computing model.  

stateless?  
text-based?  
client-server?  

### CGI and SSI ###
---

?

### HTTP Request
---
#### Request methods

GET —Tells the server to return the specified resource.  
HEAD —The same as GET except that the server must not return a message body. 
This method is often used to get the response headers without carrying the weight of the rest of the message body over the network.  
POST —Tells the server that the data in the message body should be passed to the resource identified by the URI. What the server does with the message body is up to the server.  
PUT —Tells the server that the data in the message body should be the resource at the given URI. 
If data already exists at the resource identified by the URI, that data is replaced. 
Otherwise, a new resource is created at the place where the URI is.  
DELETE —Tells the server to remove the resource identified by the URI.  
TRACE —Tells the server to return the request. This way, the client can see what the intermediate servers did to the request.  
OPTIONS —Tells the server to return a list of HTTP methods that the server supports.  
CONNECT —Tells the server to set up a network connection with the client. This method is used mostly for setting up SSL tunneling (to enable HTTPS).  
PATCH —Tells the server that the data in the message body modifies the resource identified by the URI.

#### Idempotent and Safe request methods
A method is considered **safe** if it doesn’t change the state of the server—that is, the
server provides only information and nothing else.  

A method is considered **idempotent** if the state of the server doesn’t change the second
time the method is called with the same data. Safe methods by definition are consid-
ered idempotent as well (though obviously not the other way around).

GET, HEAD, OPTIONS, TRACE - idempotent and safe  
PUT, DELETE - idempotent but not safe  
POST - neither idempotent nor safe

#### Browser support for request methods

#### Request headers
Common HTTP request headers as described in [RFC 7231](https://tools.ietf.org/html/rfc7231)
| Header field | Description |
| --- | --- |
| Accept | Content types that are acceptable by the client as part of the HTTP response. For example, Accept: text/html signals to the server that the client wants the response body’s content type to be in HTML.|
| Accept-Charset | The character sets required from the server. For example, Accept-Charset: utf-8 tells the server that the client wants the response body to be in UTF-8.|
| Authorization | This is used to send Basic Authentication credentials to the server.
| Cookie | The client should send back cookies that were set by the calling server. If the server had set three cookies at the browser previously, the Cookie header field will contain all three cookies in a semicolon-delimited name-value pair string. For example: Cookie: my_first_cookie=hello; my_second_cookie=world |
| Content-Length | The length of the request body in octets.
| Content-Type | The content type of the request body (when there’s a request body). When a POST or a PUT is sent, the content type is by default x-www-form-urlen-coded. But when uploading a file (using the HTML input tag with the type attri- bute set to file, or otherwise) the content type should be multipart/ form-data.
| Host | The name of the server, along with the port number. If the port number is omitted, it will be resolved as port 80.|
| Referrer | The address of the previous page that linked to the requested page.
| User-Agent | Describes the calling client.

### HTTP Response
---
#### Response status codes
#### Response headers

### HTML
---
?

### URI
---
?

### HTTP/2
---
?

### MVC
---
>The MVC pattern divides a program into three parts: model, view, and controller. The model is a representation of the underlying data, the view is a visualization of the model for the user, and the controller uses input from the user to modify the model. When the model changes, the view updates automatically to show the latest visualization.

### First web app using Go
---
```go
package main
import (
    "fmt"
    "net/http"
)

func handler(writer http.ResponseWriter, request *http.Request) {
    fmt.Fprintf(writer, "Hello World, %s!", request.URL.Path[1:])
}

func main() {
    http.HandleFunc("/", handler)
    http.ListenAndServe(":8080", nil)
}

```