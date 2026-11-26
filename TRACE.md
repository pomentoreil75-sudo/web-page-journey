#URL Trace Investigation

**Website Used**
https://www.dorsu.edu.ph

nslookup Output

C:\Users\user>nslookup www.dorsu.edu.ph
Server:  homerouter.cpe
Address:  fe80::d4aa:b0:4932:300b

Non-authoritative answer:
Name:    www.dorsu.edu.ph
Addresses:  2606:4700:3036::6815:1e68
          2606:4700:3036::ac43:acbf
          104.21.30.104
          172.67.172.191


The Journey of a URL
1. The URL
The URL used in this investigation is https://www.dorsu.edu.ph. The protocol is HTTPS, which provides a secure connection. The domain name is www.dorsu.edu.ph and the path is "/" because it points to the homepage of the website.

2. DNS Lookup
When the URL is entered into the browser, the browser needs to find the website's IP address. It sends a request to a DNS server, which translates the domain name into an IP address. This allows the browser to locate the correct web server.

3. Connection
After receiving the IP address, the browser establishes a connection with the web server. Since the website uses HTTPS, encryption is used to secure communication between the browser and server. This protects data from being intercepted.

4. HTTP Request
The browser sends an HTTP GET request to the server. This request asks for the homepage and any resources needed to display the page correctly.

5. HTTP Response
The server responds with an HTTP response. The response includes a status code, headers, and the HTML content of the webpage. If successful, the server typically returns a status code of 200 OK.

6. Rendering
The browser reads the HTML and creates the Document Object Model (DOM). CSS files are processed to create the CSS Object Model (CSSOM). The browser combines them, performs layout calculations, and paints the webpage on the screen. Additional requests are also made for images, JavaScript files, and stylesheets.

URL Trace Diagram
<img width="2448" height="3264" alt="image" src="https://github.com/user-attachments/assets/e53c305d-3120-4a23-9316-de4b3880d8d0" />

Questions and Answers
1. Which computer is the client and which is the server?
The client is my computer running the web browser. The server is the computer hosting the DOrSU website.

2. If the DNS lookup fails, what does the user see?
The browser cannot locate the website and usually displays an error message such as "This site can't be reached."

3. What is the difference between 200, 301, and 404?
200 OK means the page loaded successfully.
301 Moved Permanently means the page has been transferred to a new address.
404 Not Found means the requested page does not exist.
