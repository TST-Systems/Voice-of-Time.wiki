The request handler is a [server](Server)-side system for processing incoming requests from clients. 

Fot this it uses a modular system for registering new Request executer and handling them by request Type. -> Request Executer

Each request executer has a function to call, when a request of that type comes in and an option to forbit the usage for non authorized users (Logged in/Registered). The function receives the parts of the incoming request ([Body](Body-(IVOTPBody)) and [Header](Header-(IVOTPHeader))) and the [socket/connection](Server-Connection-handler) that triggert it. An executer will then return a [body](Body-(IVOTPBody)) and [header](Header-(IVOTPHeader)) to be send back to the client as answer.