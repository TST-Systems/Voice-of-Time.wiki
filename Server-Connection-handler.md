Each incoming connection from the [connection listener](Connection-listener) will be handled by the connection handler.

This includes a Full-Duplex functionality with a separate Reader and Writer from and to the client.

The reader reads the entire time for incoming [packages](Package-(VOTP)) and then processes it by the [Client request handler](Request-handler).