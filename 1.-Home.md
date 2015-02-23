# SocketBI

Data access framework designed for use in a BI environment that uses socket communication between client and server

Server controls access to data
Client controls presentation

## Server
Runs on nodejs. This solution is designed around the server socket API which has been implemented using socket.io.

Server can send alerts and updates to client asynchronously if the client has registered for them.

## Client
A socketbi.js client side library is provided. 

A web client is implemented as part of this solution using the client side library. However, it is possible to use the API and the client side library to build any client.

Data is fetched by making a call to the socketbi.js API.  Server receives the auth credentials and parameters and then gets the data and returns it on the socket.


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



