Following is full list of supported Linq methods in JsonQuery.Net. You can reference [.net document](https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable?view=net-9.0) if not familiar with standard .net Linq extensions methods, the effect are same.

### aggregate(query for [aggregatedValue, nextValue])

input:

```json
{
  "friends": [
    {"name": "Chris", "age": 1, "city": "New York"},
    {"name": "Emily", "age": 2, "city": "Atlanta"},
    {"name": "Kevin", "age": 3, "city": "Atlanta"}
  ]
}
```

query:

```
.friends 
| select(.age)
| aggregate(.0 + .1)
```

output:

```json
6
```

### all(filterQuery)

input:

```json
[
  {"name": "Chris", "age": 1, "city": "New York"},
  {"name": "Emily", "age": 2, "city": "Atlanta"},
  {"name": "Kevin", "age": 3, "city": "Atlanta"}
]
```

query:

```
all(.age > 0)
```

output:

```json
true
```

### any(filterQuery)

input:

```json
[
  {"name": "Chris", "age": 1, "city": "New York"},
  {"name": "Emily", "age": 2, "city": "Atlanta"},
  {"name": "Kevin", "age": 3, "city": "Atlanta"}
]
```

query:

```
any(.age > 2)
```

output:

```json
true
```

### append(firstArrayQuery, secondArrayQuery)

input:

```json
{
  "a": [1],
  "b": 2
}
```

query:

```
append(.a, .b)
```

output:

```json
[1, 2]
```

### concat(firstArrayQuery, secondArrayQuery)

input:

```json
{
  "a": [1],
  "b": [2]
}
```

query:

```
concat(.a, .b)
```

output:

```json
[1, 2]
```

### contains(predicateQuery)

input:

```json
  [
    {"name": "Chris", "age": 1, "city": "New York"},
    {"name": "Emily", "age": 2, "city": "Atlanta"},
    {"name": "Kevin", "age": 3, "city": "Atlanta"}
  ]
```

query:

```
contains(.age > 2)
```

output:

```json
true
```

### count(filterQuery)

input:

```json
[
  {"name": "Chris", "age": 1, "city": "New York"},
  {"name": "Emily", "age": 2, "city": "Atlanta"},
  {"name": "Kevin", "age": 3, "city": "Atlanta"}
]
```

query:

```
count(.age > 1)
```

output:

```json
2
```

### distinct()

input:

```json
[1, 2, 1]
```

query:

```
distinct()
```

output:

```json
[1, 2]
```

### elementAtOrDefault(index)

input:

```json
[1, 2, 3]
```

query:

```
elementAtOrDefault(1)
```

output:

```json
2
```

### elementAt(index)

input:

```json
[1, 2, 3]
```

query:

```
elementAtOrDefault(1)
```

output:

```json
2
```

### except(firstArrayQuery, secondArrayQuery)

input:

```json
{
  "a": [1, 2, 3],
  "b": [1, 3]
}
```

query:

```
except(.a, .b)
```

output:

```json
[2]
```

### firstOrDefault(predicateQuery)

input:

```json
[1, 2, 3]
```

query:

```
firstOrDefault(get() > 1)
```

output:

```json
2
```

### first(predicateQuery)

input:

```json
[1, 2, 3]
```

query:

```
first(get() > 1)
```

output:

```json
2
```

### groupByLinq(keySelector, elementSelector)

input:

```json
[
  {"name": "Chris", "age": 1, "city": "New York"},
  {"name": "Emily", "age": 2, "city": "Atlanta"},
  {"name": "Kevin", "age": 3, "city": "Atlanta"}
]
```

query:

```
groupByLinq(.city, .name)
```

output:

```json
[
  {"key": "New York", "value": ["Chris"] },
  {"key": "Atlanta", "value": ["Emily", "Kevin"] }
]
```

### intersect(firstArrayQuery, secondArrayQuery)

input:

```json
{
  "a": [1, 2, 3],
  "b": [2, 3, 4]
}
```

query:

```
intersect(.a, .b)
```

output:

```json
[2, 3]
```

### joinLinq(outerArrayQuery, innerArrayQuery, outerKeySelector, innerKeySelector, resultSelector for [outer, inner])

input:

```json
{
  "a": [
    {"name": "Chris", "age": 1},
    {"name": "Emily", "age": 2},
    {"name": "Kevin", "age": 3}
  ],
  "b": [
    {"name": "Chris", "city": "New York"},
    {"name": "Emily", "city": "Atlanta"},
    {"name": "Kevin", "city": "Atlanta"}
  ]
}
```

query:

```
joinLinq(.a, .b, .name, .name, [.0.age, .1.city])
```

output:

```json
[
  [1, "New York"],
  [2, "Atlanta"],
  [3, "Atlanta"]
]
```
