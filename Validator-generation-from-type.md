Besides of user-provided json schema, this library also supports to generate validator from code.

```csharp
JsonValidator validator = JsonSchemaGenerator.GenerateJsonValidator<TestClass>();

// Now use validator instance as normal
```

## Supported .net types by now

Numeric types: byte, sbyte, short, ushort, int, uint, long, ulong, float, double, decimal.

Boolean, String, Dictionary<string,TAny>, JsonElement, JsonDocument, JsonNode, JsonValue, JsonArray, JsonObject, generic type of IEnumerable<TAny>, Enum, Guid, Uri, DateTimeOffset, DateTime, Nullable value type (generic type of Nullable<TValue>), Custom object.

## Supported validation attributes by now

Besides of generating validator by type, you can also indicate more constraint by Attributes, check their constructors arguments then you can get usage:

- EmailAttribute
- ExclusiveMaximumAttribute
- ExclusiveMinimumAttribute
- MaximumAttribute
- MinimumAttribute
- MultipleOfAttribute
- StringEnumAttribute
- IntegerEnumAttribute
- IPv4Attribute
- IPv6Attribute
- LengthRangeAttribute (for both string length and array length)
- MaxLengthAttribute (for both string length and array length)
- MinLengthAttribute (for both string length and array length)
- UniqueItemsAttribute (for array)
- NumberRangeAttribute
- PatternAttribute (for string)
- [JsonConverter(typeof(JsonStringEnumConverter))] (It is standard attribute and json converter from STJ for enum type and enum typed property)

Example:

```csharp
class TestClass
{
    [Maximum(2)]
    public int Prop { get; set; }

    [LengthRange(10, 20)]
    [Pattern("*abc*")]
    public string StringProp { get; set; }
}
```

## Nullable consideration (JsonSchemaGeneratorOptions.NullabilityTypeInfo)

### NullabilityPolicy.BasedOnAttribute

By default, this library will treat all .net reference types as be nullable. If you would mark some reference typed properties as be not nullable, annotate those properties with `[LateApexEarlySpeed.Json.Schema.Generator.NotNullAttribute]` - this default behavior is defined by `ReferenceTypeNullabilityPolicy`: `NullabilityPolicy.BasedOnAttribute`.

### NullabilityPolicy.BasedOnNullabilityAnnotation

This library also supports reading nullabilities of reference typed properties (fields) by [.net nullability annotation](https://learn.microsoft.com/en-us/dotnet/csharp/nullable-references) - this behavior is defined by `ReferenceTypeNullabilityPolicy`: `NullabilityPolicy.BasedOnNullabilityAnnotation`

In general, to opt in nullability annotation policy:

```csharp
var options = new JsonSchemaGeneratorOptions{ NullabilityTypeInfo = { ReferenceTypeNullabilityPolicy = NullabilityPolicy.BasedOnNullabilityAnnotation }};
JsonValidator jsonValidator = JsonSchemaGenerator.GenerateJsonValidator(type, options);
```

_Note: the well-known technical pain point of reading nullability annotation is for generic types. This has been overcome by implementing another nuget package: [LateApexEarlySpeed.Nullability.Generic](https://medium.com/@lateapexearlyspeed/net-nullability-annotation-info-reading-even-if-on-generic-type-3cdc788a1915) and referencing it._

The effect of generation is something like:

```csharp
private class CustomObjectForNullabilityAnnotationTest
{
    public int? IntegerProp1 { get; set; }
    public int IntegerProp2 { get; set; }

    public string? StringProp1 { get; set; }
    public string StringProp2 { get; set; } = null!;

    public InnerClass<List<GenericArgumentClass>?>? ObjectProp1 { get; set; }
    public InnerClass<List<GenericArgumentClass>> ObjectProp2 { get; set; } = null!;

    public class InnerClass<T>
    {
        public int? IntegerProp1 { get; set; }
        public int IntegerProp2 { get; set; }

        public string? StringProp1 { get; set; }
        public string StringProp2 { get; set; } = null!;

        public T? GenericProp1 { get; set; }
        public T GenericProp2 { get; set; } = default!;
    }

    public class GenericArgumentClass
    {
        public int? IntegerProp1 { get; set; }
        public int IntegerProp2 { get; set; }

        public string? StringProp1 { get; set; }
        public string StringProp2 { get; set; } = null!;
    }
}

JsonValidator jsonValidator = JsonSchemaGenerator.GenerateJsonValidator(typeof(CustomObjectForNullabilityAnnotationTest), options);
string jsonInstance = """
            {
              "IntegerProp1": null,
              "IntegerProp2": 1,
              "StringProp1": null,
              "StringProp2": "abc",
              "ObjectProp1": null,
              "ObjectProp2": {
                "IntegerProp1": null,
                "IntegerProp2": 1,
                "StringProp1": null,
                "StringProp2": "abc",
                "GenericProp1": null,
                "GenericProp2": [
                  {
                    "IntegerProp1": null,
                    "IntegerProp2": 1,
                    "StringProp1": null,
                    "StringProp2": "abc"
                  }
                ]
              }
            }
""";
ValidationResult validationResult = jsonValidator.Validate(jsonInstance);

Assert.Equal(true, validationResult.IsValid);
```

## Required or ignored

By default, this library will validate value of specified properties when find out those properties from json.

If you would mark some properties as required properties in json, annotate them with `[System.ComponentModel.DataAnnotations.RequiredAttribute]`

If you would mark some properties as explicit ignored ones (that is, ignore validation even if they appear in json), annotate them with `[System.Text.Json.Serialization.JsonIgnoreAttribute]`

## Custom property name (JsonSchemaGeneratorOptions.PropertyNamingPolicy)

As what System.Text.Json supports for property name, this library supports user custom property name by attributes or options:

System.Text.Json.Serialization.JsonPropertyNameAttribute:

```csharp
class CustomNamedPropertyTestClass
    {
        [JsonPropertyName("NewPropName")]
        public int Prop { get; set; }
    }
```

JsonSchemaNamingPolicy options:
- JsonSchemaNamingPolicy.CamelCase:
First word starts with a lower case character. Successive words start with an uppercase character. TempCelsius	=> tempCelsius 

- JsonSchemaNamingPolicy.KebabCaseLower: Words are separated by hyphens. All characters are lowercase. TempCelsius	-> temp-celsius

- JsonSchemaNamingPolicy.KebabCaseUpper: Words are separated by hyphens. All characters are uppercase. TempCelsius	=> TEMP-CELSIUS

- JsonSchemaNamingPolicy.SnakeCaseLower: Words are separated by underscores. All characters are lowercase. TempCelsius	-> temp_celsius

- JsonSchemaNamingPolicy.SnakeCaseUpper: Words are separated by underscores. All characters are uppercase. TempCelsius	-> TEMP_CELSIUS

- JsonSchemaNamingPolicy.SharedDefault: default option, not change original property name 

- write your own JsonSchemaNamingPolicy:
```csharp
internal class YourNamingPolicy : JsonSchemaNamingPolicy
{
    public override string ConvertName(string name)
    {
        // convert and return new name.
    }
}
```

Usage:
```csharp
JsonValidator validator = JsonSchemaGenerator.GenerateJsonValidator(type, new JsonSchemaGeneratorOptions { PropertyNamingPolicy = JsonSchemaNamingPolicy.CamelCase }));
```

Note: when specify both JsonPropertyNameAttribute on specific property and custom PropertyNamingPolicy in option, JsonPropertyNameAttribute will take higher priority over option for that property.
