Currently there is a single player module that simulates playing out video stream chunks.
The player module supports speeding up or slowing down the playback and can register listeners for stream updates.
The Xml element describing the player module:

~~~~xml
<playerModule waitIfNoChunk="true" bufferFromFirstChunk="true"
		serverStartup="10000" startupBuffering="1000" streamWindowSize="120" />
~~~~

* *waitIfNoChunk*
If this element is present, whenever a chunk that should be played is not present - the playback stops and waits for the chunk. Otherwise, the client may skip the missing chunk.
* *bufferFromFirstChunk*
If this element is present, the buffering time (which is set using the startupBuffering element) starts upon reception of a chunk or a bitmap. Otherwise, the buffering time starts upon startup of a peer. 
* *serverStartup*
The time in milliseconds that the server waits after joining the system and before starting content generation and streaming.
* *startupBuffering* 
The time in milliseconds that a node waits before starting playback.
* *streamWindowSize*
The size of the chunk window. The window starts with the currently playing chunk. Chunk in the window will be requested in pull-based streaming modules.