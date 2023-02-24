The stash message class it's being used for transferring messages with additional metadata from the client or the server and vice versa. Both can use the metadata for handling the message correctly.

The metadata consists of the following parts:
- ID for identification of message - Receipt ID
- ID of the author
- ID of receiver
- Date of creation
- Date of expiration
- Data handling instructions - Shows when to delete the file from the [stash](Stash)