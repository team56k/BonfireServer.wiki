Based on what we've discussed, the server-side API is going to be pretty simple. Here are the things that the server needs to enable people to do:

- Create new events
- Join existing events
- Tell the server their position in space
- Ask for all of the other participants in the event and their positions in space
- Tell the server about any head movements that may have occurred
- Get the head movements of all of the other participants

//TODO: function signatures, queueing model for events