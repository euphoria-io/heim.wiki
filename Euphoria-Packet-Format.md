# Overview
Euphoria communicates with all clients over standard [websockets](http://en.wikipedia.org/wiki/WebSocket). Some behavior in the web client is managed outside the the main websocket connection (notification settings, embeds).

## Data Format
Euphoria packets are string encodings of JSON data. Unicode is fully supported by Euphoria.

## Packet Structure
All packets have a top level structure with two keys: type & data. Type is a string indicating the structure and meaning of data. Data is a dictionary with contents determined by the type.
Sample:
{
'type':'<type string>',
'data':{<data dictionary>}
}

# Common Structures
There are data structures shared across packet types that describe elements common to those packet types. These are documented here and will be referenced in the types section.

## user
## message

# Types
This section describes the various possible packet types.

## ping-event
## snapshot-event
## send-event
## reply-event
## join-event
## part-event

