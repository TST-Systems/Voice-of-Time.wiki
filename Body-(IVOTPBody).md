The body can be used to transfer various types of information and data to another system. If the body is registered in the [constants](Constants), it can hold any type of information at least when it is serializable by **[JsonSerializer](https://learn.microsoft.com/de-de/dotnet/api/system.text.json.jsonserializer?view=net-7.0)**. If not, the data must be modified for use by the serializer before the body is attached to the package. (e.g. Aes key -> 2x byte[])

They are currently several different types of bodies:
- Abstract Data -> used for data types which uses another type of data
- Array Data -> used for arrays of values
- Single Data -> used for a single value
- Secure Data -> used for secure key transfer
- Stash Data -> used for client-client messages

Each type of request is currently directly bound to a type of body. There's currently no way to use other types of data which work similar as the expected.
