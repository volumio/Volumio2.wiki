## Introduction

The most used API transport in Volumio2 is Websockets as they allow almost real time communication with multiple clients. Volumio's WebUI gets and sends data (almost) exclusively via WS. Volumio's WS layer is powered by [Socket.io](http://socket.io/).

## Scenarios

Websocket Communication in Volumio is identifiable in the most basic server\client architecture. The Server is Volumio itself (aka the host where Volumio is running), the client can be one or more WebUIs or other consumers (Apps and so on). In some cases, Volumio hosts can also act as client, to communicate with other hosts on the same network.

## Events 
Socket.io allows to invoke events triggered by other events, emit and receive commuications (on its most basic implementation. As an example, defining which event should be invoked on a client connection  looks like:

    self.libSocketIO.on('connection', function (connWebSocket) {
    function()
    });

This way, we can define what event should be triggered when a particular message is received: 

    connWebSocket.on('bringmepizza', function () {
    function(givehimpizza)
    });

## Events Documentation

### Get Player State CHANGED

     GetState

Reply:
       ` `{"status":"stop","position":0,"dynamictitle":null,"seek":0,"duration":0,"samplerate":null,"bitdepth":null,"channels":null,"volume":100,"mute":false,"service":null}`

Where 

* **status** is the status of the player
* **position** is the position in the play queue of current playing track (if any)
* **dynamictitle** is the title
* **seek** is track's current elapsed play time
* **duration** track's duration
* **samplerate** current samplerate
* **bitdepth** bitdepth
* **channels** mono or stereo
* **volume** current Volume
* **mute** if true, Volumio is muted
* **service** current playback service (mpd, spop...)

### Browse Music Library (TO BE PARTIALLY IMPLEMENTED)

    BrowseLibrary objBrowseParameters CHANGED

Where objBrowseParameters are the parameters we want to dig into. This returns the desired level in the music library along with navigation and pagination informations.

     {
        navigation: {
          prev: {
            uri: ''
          },
          next: {
            uri: ''
          },
          pagination: {
            currentPage: 1,
            totItems: 20,
            itemsPerPage: 10,
            totPages: 2,
          },
          list: [
            {track: 'track a', artist: 'artist a', uri: 'uri'},
            {track: 'track b', artist: 'artist b', uri: 'uri'},
            {track: 'track c', artist: 'artist c', uri: 'uri'}
          ]
        }
      }
    }
  }
}

### Get Music Library Available filters 

     getBrowseFilters CHANGED

This returns available filters (browse by) 

      {name:'Genres by Name', index: 'index:Genres by Name'},
      {name:'Artists by Name', index: 'index:Artists by Name'},
      {name:'Albums by Name', index: 'index:Albums by Name'},
      {name:'Albums by Artist', index: 'index:Albums by Artist'},
      {name:'Tracks by Name', index: 'index:Tracks by Name'}

### Get Music Sources (TO BE IMPLEMENTED) 

    getBrowseSources

This returns a list of available Music Sources 

    {name:'USB', uri: 'usb'},
    {name:'NAS', uri: 'nas'},
    {name:'Web Radio', uri: 'web-radio'},
    {name:'Spotify', uri: 'spotify'}

### Get Current Play Queue

    GetQueue CHANGED

### Remove Item from queue 
    volumioRemoveQueueItem N

where N is the track number in the queue, 0 for the first, 9 for the tenth and so on 

### Add Item to Queue

    AddQueueUids uids CHANGED

where uids is the UID of the item we want to add 

### Set the Volume

    volume VolumeInteger

Where VolumeInteger is a numeric (0-100) volume level

To mute\unmute
   
    volume mute
    volume unmute

When Volume is already muted, sending another "mute" emit will result in Volume being unmuted 


### Simple Playback Commands  CHANGED

* **Play:** Play
* **Pause:** Pause
* **Stop:** Stop
* **Previous:** Previous
* **Next:** Next
* **Update Spotify Tracklist:** spopUpdateTracklist
* **Rebuild Volumio Library:** RebuildLibrary

