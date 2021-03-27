Notes Node.js Crash Course

## #2 - Node.js Basics
### Browser VS Node
In the browser
- Window is the global object
  - Like window.setTimeout
  - Window can be left out, because its presence is implied

In node
- Window is **not** the global object
  - **Global** is the global object
  - Represents the global context in a node environment


### Global object
As can be seen above, the global object in node is different from the global object in window.
This means that most of the things in the window object we can't excess in node, such as DOM methods like the querySelector.


### Dirname & Filename
- dirname = directory name
  - gets the absolute path of the current folder that the file is in

- filename
  - gets the absolute path of the current folder that the file is in **WITH** the file name added on


## #3 - Clients & Servers
### IP addresses and domains
GET Request
- Is made every time we go to a different webpage, either by a link or typing it directly into the address bar
- We're sending a **GET Request** to the server to get a certain resource (like an HTML webpage)
  - Communication via HTTP

POST Request
- Used to send data to a server from something like a webform


### Creating a server
In node, you manually create a server which lives on the back-end of your website.
This server listens for requests from the browser and then decide what responses to send to the browser.


### Localhost & Port numbers
Localhost
- Like a domain name you'd use on the web

Port numbers
- Like a door into a computer



## #4 - Requests & Responses
### Request object

### Response object
- What we use to send a response to the browser