# Introduction
This page serves as explanation to the code developed in relation to the Volumio forum discussion at : 
[Volumio Architecture](http://volumio.org/forum/dedicated-volumio-database-and-play-queue-t1855-10.html)

# Interfaces
Interfaces Module have the duty to take care of all the incoming request. There will be one interface for the WebUI, one interface for MPD third parties clients, one interface for Spotify Clients etc
Every interface must parse the specific request and translate it in the Volumio Core format, so every interface will forward the (translated) request to the Volumio Core Module.
Once Volumio core has executed the requested command, it will pass the response to the caller, it's duty of the caller to take the Volumio Core Response and translate it in the specific format for the client.

For examples see : interface-mpd.js and interface-webUI.js

# Volumio Core Module
The Volumio Core Module will act as main hub for every interface. It will provide a set of functions to the interfaces and will call the "right system service implementation" for handling all the incoming request. 

For examples see : core-commandrouter.js

#  Service Implementation
This layer will serve as an abstraction between volumio core and all the service such as MPD and Spop. A module in this layer can be replaced by another at the condition that the method signature will be unchanged. In this way we decouple the core from the underling services.

The sketchy controller-mpd.js exemplify this.