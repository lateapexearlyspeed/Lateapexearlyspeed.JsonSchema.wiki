Besides of standard keywords defined in json schema specification, library supports to create custom keyword for additional validation requirement. Eg:

```
{
  "type": "object",
  "properties": {
    "prop1": {
      "customKeyword": "Expected value"
    }
  }
}
```

Register the custom keyword globally when the keyword should be available to all `JsonValidator` instances in the current process:

```csharp
// Add new keyword type CustomKeyword. It will check and throw if a keyword type
// with the same keyword name and dialect already exists in the global ValidationKeywordRegistry.
ValidationKeywordRegistry.Global.AddKeyword<CustomKeyword>();

// Or, set keyword type CustomKeyword. If the specified keyword name and dialect do not exist,
// it is added; otherwise it is updated with the new keyword type.
ValidationKeywordRegistry.Global.SetKeyword<CustomKeyword>();
```

Register the custom keyword on a specific `JsonValidatorOptions` instance when different validators need independent custom keyword registrations:

```csharp
var options = new JsonValidatorOptions();

// Add keyword only for validators created with this options instance.
options.KeywordRegistry.AddKeyword<CustomKeyword>();

// Or, set/replace keyword only for validators created with this options instance.
options.KeywordRegistry.SetKeyword<CustomKeyword>();

var jsonValidator = new JsonValidator(jsonSchema, options);
```

When resolving a keyword implementation, the per-`JsonValidatorOptions` keyword registry takes higher precedence than `ValidationKeywordRegistry.Global`. Resolution is based on both keyword name and dialect. If the option-level registry does not contain an implementation for that specific keyword name and dialect, the global registry is used as fallback.

```csharp
[Keyword("customKeyword")] // It is your custom keyword name
[JsonConverter(typeof(CustomKeywordJsonConverter))] // Use 'CustomKeywordJsonConverter' to deserialize to 'CustomKeyword' instance out from json schema text
internal class CustomKeyword : KeywordBase
{
    private readonly string _customValue; // Simple example value

    public CustomKeyword(string customValue)
    {
        _customValue = customValue;
    }

    // Do your custom validation work here
    protected override ValidationResult ValidateCore(JsonInstanceElement instance, JsonSchemaOptions options)
    {
        if (instance.ValueKind != JsonValueKind.String)
        {
            return ValidationResult.ValidResult;
        }

        return instance.GetString() == _customValue
            ? ValidationResult.ValidResult
            : ValidationResult.CreateFailedResult(ResultCode.UnexpectedValue, "It is not my expected value.", options.ValidationPathStack, Name, instance.Location);
    }
}
```

```csharp
internal class CustomKeywordJsonConverter : JsonConverter<CustomKeyword>
{
    // Library will input json value of your custom keyword: "customKeyword" to this method.
    public override CustomKeyword? Read(ref Utf8JsonReader reader, Type typeToConvert, JsonSerializerOptions options)
    {
        // Briefly: 
        return new CustomKeyword(reader.GetString()!);
    }

    public override void Write(Utf8JsonWriter writer, CustomKeyword value, JsonSerializerOptions options)
    {
        throw new NotImplementedException();
    }
}
```
