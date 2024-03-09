## Nullable consideration

By default, this library will treat all .net reference types as be nullable. If you would mark some reference typed properties as be not nullable, annotate those properties with `[LateApexEarlySpeed.Json.Schema.Generator.NotNullAttribute]`

## Required or ignored

By default, this library will validate value of specified properties when find out those properties from json.

If you would mark some properties as required properties in json, annotate them with `[System.ComponentModel.DataAnnotations.RequiredAttribute]`

If you would mark some properties as explicit ignored ones (that is, ignore validation even if they appear in json), annotate them with `[System.Text.Json.Serialization.JsonIgnoreAttribute]`

## Custom property name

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
