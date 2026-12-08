---
aliases:
  - Hpyertext Transfer Protocol
---
#Networking 08-12-2026
[[NETWORKING BASICS]]

--- 
stands for ==**Hypertext Transfer Protocol**==, the core request–response rule set that web browsers and servers use to load web pages and exchange data across the internet

- **Client–server flow:** A client (like a web browser or mobile app) sends an HTTP request to a server, and the server replies with an HTTP response containing status info and any requested content (such as HTML, images, or JSON). 
- **Common methods:** `GET` fetches data, `POST` sends new data (like a form), `PUT` or `PATCH` updates existing data, and `DELETE` removes resources. 
- **Status codes:** Servers summarize outcomes with numbers—`200 OK` means success, `300s` indicate redirects, `404 Not Found` points to a missing page, and `500s` signal server errors.
- **Stateless by default:** Each request is treated independently unless paired with tools like cookies or tokens to remember session state.
- **[[HTTPS]]:** The secure version of HTTP encrypts traffic using [[SSL]]/[[TLS]] so third parties can't read or tamper with data in transit. 