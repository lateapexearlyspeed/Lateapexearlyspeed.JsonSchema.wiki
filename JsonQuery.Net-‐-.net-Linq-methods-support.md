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

### lastOrDefault(predicateQuery)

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
lastOrDefault(.city == "Atlanta")
```

output:

```json
{"name": "Kevin", "age": 3, "city": "Atlanta"}
```

### last(predicateQuery)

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
last(.city == "Atlanta")
```

output:

```json
{"name": "Kevin", "age": 3, "city": "Atlanta"}
```

### orderByDescending(keySelector)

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
orderByDescending(.age)
```

output:

```json
[
    {"name": "Kevin", "age": 3, "city": "Atlanta"},
    {"name": "Emily", "age": 2, "city": "Atlanta"},
    {"name": "Chris", "age": 1, "city": "New York"} 
]
```

### orderBy(keySelector)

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
orderBy(.age)
```

output:

```json
[
    {"name": "Chris", "age": 1, "city": "New York"},
    {"name": "Emily", "age": 2, "city": "Atlanta"},
    {"name": "Kevin", "age": 3, "city": "Atlanta"}
]
```

### prepend(arrayQuery, elementQuery)

input:

```json
{
  "a": [1, 2, 3],
  "b": "hello"
}
```

query:

```
prepend(.a, .b)
```

output:

```json
["hello", 1, 2, 3]
```

### selectMany(selectorQuery)

input:

```json
[
  {"a": [1, 2, 3]},
  {"a": [4, 5, 6]}
]
```

query:

```
selectMany(.a)
```

output:

```json
[1, 2, 3, 4, 5, 6]
```

### select(itemQuery)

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
select(.age)
```

output:

```json
[1, 2, 3]
```

### sequenceEqual(firstArrayQuery, secondArrayQuery)

input:

```json
{
  "a": [1, 2, 3],
  "b": [3, 2, 1]
}
```

query:

```
sequenceEqual(.a, .b)
```

output:

```json
false
```

### skipLast(count)

input:

```json
[1, 2, 3]
```

query:

```
skipLast(1)
```

output:

```json
[1, 2]
```

### skip(count)

input:

```json
[1, 2, 3]
```

query:

```
skip(1)
```

output:

```json
[2, 3]
```

### skipWhile(predicateQuery)

input:

```json
[1, 2, 3]
```

query:

```
skipWhile(get() < 2)
```

output:

```json
[2, 3]
```

### takeLast(count)

input:

```json
[1, 2, 3]
```

query:

```
takeLast(2)
```

output:

```json
[2, 3]
```

### take(count)

input:

```json
[1, 2, 3]
```

query:

```
take(2)
```

output:

```json
[1, 2]
```

### takeWhile(predicateQuery)

input:

```json
[1, 2, 3]
```

query:

```
takeWhile(get() < 2)
```

output:

```json
[1]
```

### union(firstArrayQuery, secondArrayQuery)

input:

```json
{
  "a": [1, 2, 3],
  "b": [2, 3, 4]
}
```

query:

```
union(.a, .b)
```

output:

```json
[1, 2, 3, 4]
```

### where(filterQuery)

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
where(.age < 3)
```

output:

```json
[
    {"name": "Chris", "age": 1, "city": "New York"},
    {"name": "Emily", "age": 2, "city": "Atlanta"}
]
```

### zip(firstArrayQuery, secondArrayQuery, resultSelectorQuery for [firstItem, secondItem])

input:

```json
{
  "a": [1, 2, 3, 4],
  "b": [2, 3, 4]
}
```

query:

```
zip(.a, .b, .0 + .1)
```

output:

```json
[3, 5, 7]
```
