---
aliases:
  - Uniform Resource Identifier
  - Uniform Resource Name
  - Uniform Resource Locator
---
#Networking 08-12-2026
[[NETWORKING BASICS]]

--- 
Uniform Resource Identifier (URI) - where Web resources and web services such as RESTful APIs are identified

A URI is a string of characters that identifies a specific network resource

a URI has two specializations:

- **Uniform Resource Name (URN)** - This identifies only the namespace of the resource (web page, document, image, etc.) without reference to the protocol.
- **Uniform Resource Locator (URL)** - This defines the network location of a specific resource on the network. [[HTTP]] or [[HTTPS]] URLs are typically used with web browsers. Other [[PROTOCOLS]] such as [[FTP]], SFTP, [[SSH]], and others can be used as a URL. A URL using SFTP might look like: sftp://sftp.example.com.

These are the parts of a URI, as shown in the figure:

- **Protocol/scheme** - [[HTTPS]] or other [[PROTOCOLS]] such as [[FTP]], SFTP, mailto, and NNTP
- **Hostname** - w​ww.example.com
- **Path and file name** - /author/book.html
- **Fragment** - #page155

![[Pasted image 20261208092042.png]]