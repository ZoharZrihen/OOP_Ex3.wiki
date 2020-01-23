= Class ThreadGameClient =

This is our main class, we use a single thread to synchronize the calls to the server.
We use this thread because we want to minimize the calls to the server, to reduce pointless calls, yet have enough calls so the robots intersect with the fruits.

== Public Methods ==



