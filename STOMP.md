# [STOMP](http://stomp.github.io/): The Simple Text Oriented Messaging Protocol

- authentication is done once per connection, rather than once per request. 
  - This boosts production and consumption efficiency


## Frames

### RECEIPT
An acknowledgment that the corresponding client frame has been received by the server (without process completion guaranteed)
- Since STOMP is stream based, the receipt is also a cumulative acknowledgment that all the previous frames have been received by the server. 
- However, these previous frames may not yet be fully processed. If the client disconnects, previously received frames should continue to get processed by the server.

### Disconnect
Use the `DISCONNECT` frame to disconnect, or close the connection to the Queue. You can include the header in the frame:
- `receipt`: (Optional) Queue will send a RECEIPT frame to the STOMP client after all previous frames with a receipt header have been successfully received. Use this for graceful disconnections.