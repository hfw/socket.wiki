These are some common questions I find on the web regarding sockets.

##How can I tell if a socket connection is alive / still connected?

The short answer for this is: You can't. Push data down the wire and anticipate an error at any point.

The long answer is: Luckily the out-of-band channel can be used to test connectivity, if the remote peer is set up to ignore certain out-of-band data. The operating system will periodically "ping" the remote peer if `SO_KEEPALIVE` is enabled, but this does not guarantee that the connection is alive anywhere between pings. In fact, even if you test the connection by pushing data across it, there is a chance that the very next data you send may fail due to anything ranging from a cable being unplugged to cosmic rays flipping a bit somewhere in the microseconds you aren't using the connection.

**In general: Always assume your next send/receive might fail.**

##Should I use datagrams for Unix sockets?

Maybe! For very short messages, yes. Unix sockets always arrive in the order they were sent. For datagrams, only one `recv()` is needed per `send()`. `StreamClient::createPair()` uses `SOCK_STREAM` and has `readUntil()` which will do a `recv()` loop for you using a supplied callback, but there is nothing stopping you from using a `DatagramServer` and `DatagramClient` with `AF_UNIX`.

**In general: No. IPC needs more room to send meaningful data, such as records and logging info.**