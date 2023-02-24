The constants class/file is a static class that holds various dictionaries, constants and Enums that are publicly available for [client](Client) and [server](Server).

The constants file consists of the following parts:
- Dictionary for Headers -> used by [package](Package-(VOTP))
- Dictionary for Bodies  -> used by [package](Package-(VOTP))
---
- Buffer size -> For data stream Buffer Size for [client](Client) and [server](Server) socket
- Transmission symbols -> used by [client](Client) and [server](Server) socket
---
- Body type register -> used by [bodies](Body-(IVOTPBody))
- Request type register -> used by request [headers](Header-(IVOTPHeader))
- Data handling register -> used by [stash messages](Stash-message)
- Receipt status register -> used by [Client](Client) to give [stashed messages](Stash-message) a status
- Internal exception code register -> used by [internal exception](Internal-exception)
