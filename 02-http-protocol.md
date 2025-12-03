# The HTTP Protocol

## Introduction

**HTTP** (Hypertext Transfer Protocol) is the foundation of data communication on the World Wide Web. It defines how messages are formatted and transmitted between web browsers and servers.

## What is HTTP?

HTTP is an **application-layer protocol** that operates on top of TCP/IP. It follows a request-response model where:

1. A client (usually a web browser) sends an HTTP request
2. A server processes the request and sends back an HTTP response

## HTTP Request Structure

An HTTP request consists of several parts:

### Request Line

```
GET /index.html HTTP/1.1
```

- **Method**: The action to perform (GET, POST, PUT, DELETE, etc.)
- **Path**: The resource being requested
- **Version**: The HTTP version being used

### Request Headers

Headers provide additional information about the request:

```
Host: www.example.com
User-Agent: Mozilla/5.0
Accept: text/html
Accept-Language: en-US
```

### Request Body

Some requests (like POST) include a body with data being sent to the server:

```
username=john&password=secret123
```

## HTTP Response Structure

An HTTP response also has several parts:

### Status Line

```
HTTP/1.1 200 OK
```

- **Version**: HTTP version
- **Status Code**: A number indicating the result (200, 404, 500, etc.)
- **Status Text**: Human-readable description

### Response Headers

```
Content-Type: text/html
Content-Length: 1234
Date: Mon, 27 Jul 2025 12:28:53 GMT
Server: Apache/2.4.1
```

### Response Body

The actual content being returned (HTML, JSON, images, etc.):

```html
<!DOCTYPE html>
<html>
  <head><title>Example</title></head>
  <body>Hello, World!</body>
</html>
```

## HTTP Methods

Common HTTP methods and their purposes:

- **GET**: Retrieve data from the server (read-only)
- **POST**: Send data to the server to create a resource
- **PUT**: Update an existing resource
- **DELETE**: Remove a resource
- **PATCH**: Partially update a resource
- **HEAD**: Like GET but only retrieves headers, not the body
- **OPTIONS**: Describes communication options for the resource

## HTTP Status Codes

Status codes indicate the result of a request:

### 2xx - Success

- **200 OK**: Request succeeded
- **201 Created**: Resource successfully created
- **204 No Content**: Request succeeded but no content to return

### 3xx - Redirection

- **301 Moved Permanently**: Resource has a new permanent URL
- **302 Found**: Resource temporarily at a different URL
- **304 Not Modified**: Cached version is still valid

### 4xx - Client Errors

- **400 Bad Request**: Invalid request syntax
- **401 Unauthorized**: Authentication required
- **403 Forbidden**: Server refuses to authorize the request
- **404 Not Found**: Resource doesn't exist
- **429 Too Many Requests**: Rate limit exceeded

### 5xx - Server Errors

- **500 Internal Server Error**: Generic server error
- **502 Bad Gateway**: Invalid response from upstream server
- **503 Service Unavailable**: Server temporarily unavailable

## HTTP vs HTTPS

**HTTPS** (HTTP Secure) is HTTP with encryption:

- Uses **TLS/SSL** to encrypt communication
- Protects against eavesdropping and tampering
- Required for transmitting sensitive data (passwords, credit cards)
- Identified by the padlock icon in browsers
- Uses port 443 instead of port 80

## HTTP Sessions and State

HTTP is **stateless** - each request is independent and the server doesn't remember previous requests. To maintain state:

### Cookies

Small pieces of data stored by the browser and sent with each request:

```
Set-Cookie: sessionId=abc123; Expires=Wed, 09 Jun 2025 10:18:14 GMT
```

### Sessions

Server-side storage of user data, identified by a session ID stored in a cookie.

## HTTP/2 and HTTP/3

Modern versions of HTTP provide improvements:

### HTTP/2

- **Multiplexing**: Multiple requests over a single connection
- **Header compression**: Reduces overhead
- **Server push**: Server can send resources before requested

### HTTP/3

- Built on **QUIC** protocol instead of TCP
- Faster connection establishment
- Better performance on poor network conditions

## Key Takeaways

- HTTP is a request-response protocol for web communication
- Requests include a method, path, headers, and optional body
- Responses include a status code, headers, and optional body
- HTTP methods (GET, POST, etc.) indicate the action to perform
- Status codes indicate success, redirection, client errors, or server errors
- HTTPS adds encryption for security
- HTTP is stateless; cookies and sessions maintain state

## Next Steps

Learn how HTTP delivers content by exploring [HTML, CSS, and JavaScript](./03-html-css-js.md), the core technologies that make up web pages.
