**#DevTools Investigation**


**#B1: Elements Panel**


I inspected the website logo using the Elements panel in Chrome DevTools. The selected element was an image tag () with the attribute alt="Reil Pomento". Its parent element was an anchor tag () that links to the website homepage.

After editing the element and refreshing the page, the changes disappeared because DevTools only modifies the webpage temporarily in the browser and does not change the actual files stored on the server.


<img width="1916" height="911" alt="image" src="https://github.com/user-attachments/assets/e8f9856b-7627-4835-b196-7d0829eaf092" />



**#B2: Styles Panel**

CSS Properties Observed
Color: #fff

Font Family: Source Serif 4, Georgia, serif

Font Size: 32px

Crossed-Out CSS Property
max-height: 60px;

Explanation
The property was crossed out because another CSS rule with higher priority overrode it.

Background Color Change
I changed the background color of the heading to red using the Styles panel and observed the effect immediately on the webpage.

<img width="1907" height="897" alt="image" src="https://github.com/user-attachments/assets/c3ec575b-908a-4d98-b1fc-c7334b7ecf71" />




**#B3: Network Panel**

**What I Checked:	 **                
Request URL,
Request Method,
Status Code,
Content-Type,
Server,
Total Number of Requests,
Total Data Transferred,
Load Time (No Throttling),
Load Time (Slow 4G),
Largest File and Its Size.

**My Findings:**
https://dorsu.edu.ph,
GET,
200 OK,
text/html,
Check Headers tab,
Check bottom of Network tab,
Check bottom of Network tab,
Approximately 2.4 s,
Record after Slow 4G test,
Check Size column in Network tab.


<img width="1917" height="900" alt="image" src="https://github.com/user-attachments/assets/95cc9930-d478-40e6-91f6-bbfbb10faf42" />



**#B4: Reflection**

A webpage makes many requests because it needs HTML, CSS, JavaScript, images, fonts, and other resources to display properly. Each file is downloaded separately by the browser. During the investigation, I observed many requests in the Network panel because the website loaded multiple stylesheets, images, and scripts. The Slow 4G test demonstrates that users with weak internet connections may experience longer loading times when accessing websites.
