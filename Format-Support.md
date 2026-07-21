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

If you need to support an additional format, implement a custom `FormatValidator` and register it before creating the `JsonValidator` that uses it:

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
FormatRegistry.Global.AddFormatType<TestCustomFormatValidator>();
```

The custom validator type must be annotated with `FormatAttribute`. It should also be instantiable by the library, so prefer a public parameterless constructor.

## Per-`JsonValidatorOptions` custom format

Besides registering custom formats in the process-wide `FormatRegistry.Global`, you can also register them on a specific `JsonValidatorOptions` instance through its `FormatRegistry`.

Custom formats registered this way are isolated to the `JsonValidator` instances created with that options instance, so different validators can use independent custom format rules:

```csharp
var options = new JsonValidatorOptions();
options.FormatRegistry.AddFormatType<TestCustomFormatValidator>();

var validator = new JsonValidator(schema, options);
```

A format validator is resolved per format name. The per-`JsonValidatorOptions` level `FormatRegistry` takes higher precedence than `FormatRegistry.Global`: the global registry is only consulted when the per-options registry has no implementation registered for that specific format name.

## Override existing format validation

Sometimes you may want to override existing standard format validation logic, not only add a new format. You can do this globally with `FormatRegistry.Global.SetFormatType<TFormatValidator>()`:

```csharp
[Format("date-time")] // this is standard format name in json schema
public class UpdatedDateTimeFormatValidator : FormatValidator
{
    public override bool Validate(string content)
    {
        // custom format validation logic here...
    }
}

// override it globally
FormatRegistry.Global.SetFormatType<UpdatedDateTimeFormatValidator>();
```

You can also override a standard format only for one `JsonValidatorOptions` instance:

```csharp
var options = new JsonValidatorOptions();
options.FormatRegistry.SetFormatType<UpdatedDateTimeFormatValidator>();

var validator = new JsonValidator(schema, options);
```

In this case, only validators created with this `options` instance use `UpdatedDateTimeFormatValidator` for `date-time`; other validators continue using the global format registry.
