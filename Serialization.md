# Serialization

This library uses its built-in serializer in order to serialize / deserialize argument values, return values and exceptions. 

## Supported Types

This serializer comes with built-in support for a lot of .NET framework types, including (but not limited to):

* Collections
  * Array
  * List<>
  * HashSet<>
  * Stack<>
  * Queue<>
  * Dictionary<,>
  * LinkedList<>
  * SortedSet<>
  * SortedList<,>
  * SortedDictionary<,>
* string, int, etc...
* KeyValuePair<,>
* Type
* IPAddress
* IPEndPoint
* TimeSpan
* DateTime
* DateTimeOffset
* Guid
* Nullable<>
* ApplicationId
* Uri
* Any Enum

If you think an important type is missing, feel free to open an issue about it.