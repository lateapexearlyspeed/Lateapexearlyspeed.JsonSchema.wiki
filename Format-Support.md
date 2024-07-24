## Standard format support

This library supports following formats currently: 
- uri
- uri-reference
- date
- time
- date-time
- email
- uuid
- hostname
- ipv4
- ipv6
- json-pointer
- regex

## Custom format support

If require more format, implement an custom FormatValidator, and register it:

```csharp
[Format("custom_format")] // this is your custom format name in json schema
public class TestCustomFormatValidator : FormatValidator
{
    public override bool Validate(string content)
    {
        // custom format validation logic here...
    }
}

// register it globally
FormatRegistry.AddFormatType<TestCustomFormatValidator>();
```

Sometimes you may want to override existing standard format validation logic, not only just add new format. You can do like following:

```csharp
[Format("date-time")] // this is standard format name in json schema
public class UpdatedDateTimeFormatValidator : FormatValidator
{
    public override bool Validate(string content)
    {
        // custom format validation logic here...
    }
}

// register it globally
FormatRegistry.SetFormatType<UpdatedDateTimeFormatValidator>();
```