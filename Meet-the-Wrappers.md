# Meet the Wrappers.
The wrappers are abound, the wrappers are everywhere. Just about every class you'll be using in EEApi inherits Wrapper. So let's learn about the Wrapper and it's inheritances!

| Property | Class Type | Purpose |
|:-------- |:----------:| -------:|
| Error    | IsError    | Provides insight on if any errors have occurred while collecting data from the EEApi.
| ToJson() | string     | Returns a serialized form of the class in Json. Also overrides ToString()