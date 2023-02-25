The request handler is a [server](Server)-side system for processing incoming requests from clients. 

Fot this it uses a modular system for registering new Request executer and handling them by request Type. -> Request Executer

Each request executer has a function to call, when a request of that type comes in and an option to forbit the usage for non authorized users (Logged in/Registered). The function receives the parts of the incoming request (body and header) and the socket/connection that triggert it. An executer will then return a body and header to be send back to the client as answer.