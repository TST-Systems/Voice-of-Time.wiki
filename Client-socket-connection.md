For each connection to any server a client socket is being used.

It provides a reader and a queued writer for a full-duplex connection. 

As already mentioned the writer is queued, so that the packages don't get send in a wild fashion. 