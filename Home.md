# SocketBI

Data access framework designed for use in a BI environment that uses socket communication between client and server

Server controls access to data
Client controls presentation

## Server
Runs on nodejs. This solution is designed around the server socket API which has been implemented using socket.io.

Server can send alerts and updates to client asynchronously if the client has registered for them.

## Client Interface
A socketbi.js client side library is provided. 

A web client is implemented as part of this solution. But it is possible to use the API and the client side library to build any client.

Once parameters and report are chosen then data is fetched by making a call to the socketbi.js API.  Server receives the auth credentials and parameters and then gets the data and returns it on the socket.

Principle: Stay on one browser page unless they right click and open in a new tab

### Main Features:
Hideable left hand folder and file hierarchy for navigation
Options to place input control panels: second left, top, right, bottom, floating
Can have multiple input control panels
Auto-apply filters on or off per panel

Navigation i.e. navigation between parent and child reports and siblings. Reports can be sorted in a hierarchy and list order. Then have an up/down/left/right button/swipe on a report which will navigate up and down the folder hierarchy, or left and right between reports in one folder.

Also need to pick up context sensitive clicks from within charts so that the appropriate parameters can be passed on drill down

### Report Types
Table (as close to excel like as possible)
Crosstab
Highcharts
Raw data
Custom Javascript

## Plugins
A customer needs to be able to create datasource and visualisation plugins which can be dropped into the client and server.

## Code Patterns and Principles
SOCKETBI is the function that contains all the other functions (login,logout, etc)

Library is an api so it must return values/functions that can be used in client callbacks. For example, after login/logout the client application needs to know that the login/logout was successful. So not sure we can just use an event approach. But maybe we can.

e.g. a logout function
This will remove the session from the client browser session cache and from the server sessions list

//destroy session
$("#logout").click(function () {
SOCKETBI.logout().done(function () {
alert("SOCKETBI session terminated."
});



