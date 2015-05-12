# Serialization

This library uses its built-in serializer in order to serialize / deserialize argument values, return values and exceptions. 

## Supported Types

This serializer comes with built-in support for a lot of .NET framework types, including (but not limited to):

* Collections
  * List<>
  * Array
  * HashSet<>
  * Stack<>
  * Dictionary<,>
  * LinkedList<>
  * SortedSet<>
  * SortedList<,>
  * SortedDictionary<,>
* string, int, etc...
* KeyValuePair<,>
* IPAddress
* IPEndPoint
* Type

If you think an important type is missing, feel free to open an issue about it.