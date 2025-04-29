## Performance comparison of JSON Schema implementations for .NET

Have a look at this [blog article](https://medium.com/@lateapexearlyspeed/performance-comparison-of-json-schema-implementations-for-net-ead3d092a473) to demonstrate performance advantage of this library comparing with other existing famous and popular libraries, the benchmark data is from official Json Schema test suite.

## Performance result about validating single 'full-keywords' schema

'Lateapexearlyspeed.Json.Schema' has good performance compared with existing more popular and excellent .Net implementations in common cases by BenchmarkDotnet result.

*Some Benchmark result (note they are compared under same use pattern - see [Performance Tips](#performance-tips) ):*

BenchmarkDotNet v0.13.10, Windows 11 (10.0.22631.3737/23H2/2023Update/SunValley3)

12th Gen Intel Core i7-12800H, 1 CPU, 20 logical and 14 physical cores

.NET SDK 8.0.202

  [Host]     : .NET 6.0.31 (6.0.3124.26714), X64 RyuJIT AVX2

  DefaultJob : .NET 6.0.31 (6.0.3124.26714), X64 RyuJIT AVX2
  
### Non-reuse Json Schema instance:
*Valid data case:*
| Method                              | Mean        | Error    | StdDev   | Gen0    | Gen1   | Allocated |
|------------------------------------ |------------:|---------:|---------:|--------:|-------:|----------:|
| ValidateByPopularSTJBasedValidator  | 1,389.43 us | 9.956 us | 8.826 us | 11.7188 | 5.8594 | 152.38 KB |
| ValidateByThisValidator             |    58.24 us | 0.789 us | 0.699 us |  4.5166 | 0.2441 |  56.15 KB |

### Reuse Json Schema instance:
*Valid data case:*
| Method                             | Mean        | Error     | StdDev    | Gen0    | Gen1   | Allocated |
|----------------------------------- |------------:|----------:|----------:|--------:|-------:|----------:|
| ValidateByPopularSTJBasedValidator |    31.19 us | 0.602 us  | 0.863 us  |  4.5166 | 0.2441 |  55.71 KB |
| ValidateByThisValidator            |    15.98 us | 0.202 us  | 0.189 us  |  2.0752 |      - |   25.6 KB |

*Invalid data case:*
| Method                             | Mean        | Error     | StdDev     | Median      | Gen0    | Gen1   | Allocated |
|----------------------------------- |------------:|----------:|-----------:|------------:|--------:|-------:|----------:|
| ValidateByPopularSTJBasedValidator |    65.04 us |  2.530 us |   7.341 us |    66.87 us |  4.5776 | 0.1221 |  56.42 KB |
| ValidateByThisValidator            |    15.47 us |  1.160 us |   3.421 us |    17.14 us |  1.4954 |      - |  18.45 KB |

Note: "STJ" means "System.Text.Json" which is built-in json package in .net sdk, this library is also based on it.

*Benchmark Schema:*

```
{
  "$id": "http://main",
  "type": "object",

  "additionalProperties": false,
  "patternProperties": {
    "propB*lean": {
      "type": "boolean"
    }
  },
  "dependentRequired": {
    "propNull": [ "propBoolean", "propArray" ]
  },
  "dependentSchemas": {
    "propNull": {
      "type": "object"
    }
  },
  "propertyNames": true,
  "required": [ "propNull", "propBoolean" ],
  "maxProperties": 100,
  "minProperties": 0,
  "properties": {
    "propNull": {
      "type": "null"
    },
    "propBoolean": {
      "type": "boolean",
      "allOf": [
        true,
        { "type": "boolean" }
      ]
    },
    "propArray": {
      "type": "array",
      "anyOf": [ false, true ],
      "contains": { "type": "integer" },
      "maxContains": 100,
      "minContains": 2,
      "maxItems": 100,
      "minItems": 1,
      "prefixItems": [
        { "type": "integer" }
      ],
      "items": { "type": "integer" },
      "uniqueItems": true
    },
    "propNumber": {
      "type": "number",
      "if": {
        "const": 1.5
      },
      "then": true,
      "else": true,
      "enum": [ 1.5, 0, 1 ]
    },
    "propString": {
      "type": "string",
      "maxLength": 100,
      "minLength": 0,
      "not": false,
      "pattern": "abcde"
    },
    "propInteger": {
      "$ref": "#/$defs/typeIsInteger",
      "exclusiveMaximum": 100,
      "exclusiveMinimum": 0,
      "maximum": 100,
      "minimum": 0,
      "multipleOf": 0.5,
      "oneOf": [ true, false ]
    }
  },
  "$defs": {
    "typeIsInteger": { "$ref": "http://inside#/$defs/typeIsInteger" },
    "toTestAnchor": {
      "$anchor": "test-anchor"
    },
    "toTestAnotherResourceRef": {
      "$id": "http://inside",
      "$defs": {
        "typeIsInteger": { "type": "integer" }
      }
    }
  }
}
```

*Valid benchmark data:*

```
{
  "propNull": null,
  "propBoolean": true,
  "propArray": [ 1, 2, 3, 4, 5 ],
  "propNumber": 1.5,
  "propString": "abcde",
  "propInteger": 1
}
```

*Invalid benchmark data:*

```
{
  "propNull": null,
  "propBoolean": true,
  "propArray": [ 1, 2, 3, 4, 4 ], // Two '4', duplicated
  "propNumber": 1.5,
  "propString": "abcde",
  "propInteger": 1
}
```

## <a name="performance-tips"></a> Performance Tips
Reuse instantiated JsonValidator instances (which basically represent json schema) to validate incoming json instance data if possible in your cases, to gain better performance. `Validate()` on shared JsonValidator instance is thread-safe.