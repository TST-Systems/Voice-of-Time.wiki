The package consists of two parts a [header](Header-(IVOTPHeader)) and a [body](Body-(IVOTPBody)) (and a ID).

![image](https://user-images.githubusercontent.com/72736935/220926997-9c1a8f97-24c8-4a29-9161-417f5f35f169.png)

It is being used for communication over the Internet. For that reason it will be serialized in JSON and send as bytes to the receiver. The package uses 2 interfaces for its [body](Body-(IVOTPBody)) and its [header](Header-(IVOTPHeader)) for modularity. This requires a system in the background that works with generic [bodies](Body-(IVOTPBody)) and [headers](Header-(IVOTPHeader)) for serialization. For this reason, it has its own serialization function which converts all parts of itself to JSON string and combines them afterward. In addition to that it also has a pre-header for the information about the type of the body and the [header](Header-(IVOTPHeader)). 

![image](https://user-images.githubusercontent.com/72736935/220929620-3c7dd22c-c121-435c-b1c8-bf8f6b8dddf5.png)

Furthermore, it includes a package ID for sending and receiving reasons. For deserialization, a constructor is used.