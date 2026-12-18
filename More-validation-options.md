## More validation options

### Dialect (schema version) selection

"Lateapexearlyspeed.Json.Schema" supports json schema versions: draft7, draft2019 and draft2020 (which are most commonly used and LTS versions), which means your json schema can be as following:

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#", // or https://json-schema.org/draft/2019-09/schema, https://json-schema.org/draft/2020-12/schema
  "properties": {
    "foo": { "type": "integer" },
    "bar": { "type": "string" }
  }
}
```

based on standard, `$schema` keyword in json schema is to declare which dialect of JSON Schema the schema was written for, and this library will recognize this and use corresponding semantics to parse current json schema.

For some json schema which have no `$schema` keyword, e.g:

```json
{
  "properties": {
    "foo": { "type": "integer" },
    "bar": { "type": "string" }
  }
}
```

this library will use default dialect (draft2020) to parse current non-$schema json schema. You can configure this "default" dialect value by `JsonValidatorOptions.DefaultDialect`:

```csharp
class JsonValidatorOptions
{
    /// <summary>
    /// Gets or sets a value that determines default dialect when there is no '$schema' identifier in Json schema. The default value is <see cref="DialectKind.Draft202012"/>.
    /// </summary>
    public DialectKind DefaultDialect { get; set; }
}

var jsonValidator = new JsonValidator(schema, new JsonValidatorOptions { DefaultDialect = DialectKind.Draft7 }); // use draft7 as default version
```

### Case-insensitive property names matching

"Lateapexearlyspeed.Json.Schema" supports to validate JSON data with case-insensitive property names matching.
Note because this implementation is based on standard JSON Schema (case sensitive) so caller needs to opt in to enable this option explicitly:

```csharp
/// <summary>
/// Gets or sets a value that determines whether a property's name uses a case-insensitive comparison during validation. The default value is false.
/// </summary>
/// <returns>
/// true to compare property names using case-insensitive comparison; otherwise, false.
/// </returns>
public bool PropertyNameCaseInsensitive { get; set; }
```

Example:

```csharp
string jsonSchema = """
    {
      "properties": {
        "A": {
                "properties": { 
                  "B": {"type": "string"} 
                }
        }
      }
    }
    """;

string jsonInstance = """
    {
      "a": {
        "b": 123
      }
    }
    """;

// By default, JSON Schema validation is property names case sensitive, so instance data's property names are not matched:
ValidationResult validationResult = new JsonValidator(jsonSchema).Validate(jsonInstance);
Assert.True(validationResult.IsValid);

// Opt in to feature of property names case Insensitive:
validationResult = new JsonValidator(jsonSchema, new JsonValidatorOptions { PropertyNameCaseInsensitive = true }).Validate(jsonInstance);

Assert.False(validationResult.IsValid);

Assert.Equal("Expect type(s): 'String' but actual is 'Number'", validationResult.ErrorMessage);
Assert.Equal("/a/b", validationResult.InstanceLocation!.ToString());
Assert.Equal("/properties/A/properties/B/type", validationResult.RelativeKeywordLocation!.ToString());
```

### Static cache size of regular expression

Library includes a global static cache for regular expression instances, which can not only cache recent used regex instances by LRU manner but also manage Regex instances' warm-up timing based on individual instances' usage, this is different from static cache for standard System.Text.RegularExpressions.Regex.

All pattern-related keywords even across JsonValidator instances share this global cache so to improve regular expression related performance. To configure maximum number of entries in the current static cache, use:

```csharp
public class JsonValidator
{
    public static int GlobalRegexCacheSize { get; set; }
}
```

### How long a pattern matching method should attempt a match before it times out

As mentioned in best practice of regex usage:

> when using System.Text.RegularExpressions to process untrusted input, pass a timeout. A malicious user can provide input to RegularExpressions, causing a Denial-of-Service attack.

this library supports passing corresponding regex timeout when call Validate() against different json instances.

```csharp
public class JsonSchemaOptions
{
    /// <summary>
    /// Gets or sets a value that specifies how long a pattern matching method should attempt a match before it times out.
    /// </summary>
    /// <returns>A time-out interval, or System.Text.RegularExpressions.Regex.InfiniteMatchTimeout" to indicate that the pattern matching method should not time out. The default is RegexFactory.DefaultMatchTimeout.</returns>
    public TimeSpan RegexMatchTimeout { get; set; }
}
```

### Validation timeout

For some valid schemas, validation work can grow exponentially with the nesting depth of the JSON instance. A typical case is a recursive schema with `oneOf` / `anyOf` over several definitions. Even a small document can then keep a thread busy for a long time. The library already protects regex matching with `RegexMatchTimeout`. To put an upper bound on the whole `Validate()` call when validating untrusted input, set `JsonSchemaOptions.ValidationTimeout`:

```csharp
public class JsonSchemaOptions
{
    /// <summary>
    /// Gets or sets a value that specifies how long a validation method should run before it times out.
    /// </summary>
    /// <returns>A time-out interval, or JsonValidator.InfiniteValidationTimeout to indicate that the validation method should not time out. The default is JsonValidator.InfiniteValidationTimeout.</returns>
    public TimeSpan ValidationTimeout { get; set; }
}
```

When the timeout is exceeded, `Validate()` throws `ValidationTimeoutException` instead of returning a `ValidationResult`. This lets callers tell "validation took too long" apart from "instance is invalid":

```csharp
try
{
    ValidationResult validationResult = jsonValidator.Validate(instance, new JsonSchemaOptions
    {
        ValidationTimeout = TimeSpan.FromMilliseconds(500)
    });
}
catch (ValidationTimeoutException e)
{
    // e.ValidationTimeout: the configured timeout
}
```

Notes:

- The default is `JsonValidator.InfiniteValidationTimeout`, which means validation never times out.

### Validation output format

This library supports 2 output format by configuring `JsonSchemaOptions.OutputFormat`:

- **FailFast** (default): Indicates that only first failed validation node found out will be returned. This will enable **fast-fail** pattern (eg. one of the cases is when one failed validation keyword is found, it may skip follow-up keywords validation inside same json schema)

- **List**: Indicates that all failed validations will be returned

### Annotation collection

JSON Schema annotation collection is disabled by default. Enable it when creating the `JsonValidator` by setting `JsonValidatorOptions.CollectAnnotations`:

```csharp
var jsonValidator = new JsonValidator(jsonSchema, new JsonValidatorOptions
{
  CollectAnnotations = true
});
```

To receive collected annotations from `ValidationResult.Annotations`, validation must use `OutputFormat.List`:

```csharp
ValidationResult validationResult = jsonValidator.Validate(instance, new JsonSchemaOptions
{
  OutputFormat = OutputFormat.List
});
```

Annotations are reported only for valid validation results, successful schema applications, and annotation keywords that apply to the current instance type.

For details about annotation result fields, examples, and test coverage, see [Annotation Support](https://github.com/lateapexearlyspeed/Lateapexearlyspeed.JsonSchema/wiki/Annotation-Support).

### Validation error message generation

Human-readable validation error messages are generated by default. For failure-heavy workloads that only require validation status and structured diagnostics, message generation can be disabled through `JsonSchemaOptions.GenerateErrorMessages`:

```csharp
ValidationResult validationResult = jsonValidator.Validate(
    instance,
    new JsonSchemaOptions
    {
        GenerateErrorMessages = false
    });
```

When `GenerateErrorMessages` is `false`, built-in validators set `ValidationError.ErrorMessage` to `string.Empty` while retaining other structured diagnostic information, including:

- `ResultCode`
- `Keyword`
- `InstanceLocation`
- `RelativeKeywordLocation`
- `SchemaResourceBaseUri`
- `SubSchemaRefFullUri`

Disabling message generation can reduce memory allocations in failure-heavy validation workloads.

This option is independent of `OutputFormat` and can be combined with either `OutputFormat.FailFast` or `OutputFormat.List`:

```csharp
var options = new JsonSchemaOptions
{
    OutputFormat = OutputFormat.List,
    GenerateErrorMessages = false
};
```

Custom keyword implementations are responsible for honoring this option and should avoid constructing error messages or invoking error-message delegates when it is disabled.

### Remote http schema cache expiration time

This library supports remote (http) schema reference, it will access network to retrieve http schema content by specified url.
The http response is cached globally, and you can configure its global expiration time by:

```csharp
public class JsonValidator
{
    public static int HttpDocumentCacheAbsoluteExpiration { get; set; } // it is relative to cache creation time, default is 1 hour.
}
```

### JSON arrays comparison options

This library supports to specify JSON arrays comparison implementation. JSON arrays comparison is used in keywords e.g. `const` and `uniqueItems` and so on. By default, standard JSON schema defines JSON arrays are same as _Equality_ which considers elements order. However this library also supports options to compare arrays by other manners e.g. _orderless_, or, implement customized array comparison.

JSON arrays comparison implementation is specified by configuring `JsonSchemaOptions.JsonArrayEqualityComparer`:

- **JsonCollectionEqualityComparer.Equality** (default): Indicates to compare JSON arrays considering elements order.

    `[1, 2, 3]` node and `[3, 2, 1]` node will be treated as different JSON arrays during schema validation.

- **JsonCollectionEqualityComparer.Equivalence**: Indicates to compare JSON arrays ignoring elements order.

    `[1, 2, 3]` node and `[3, 2, 1]` node will be treated as same JSON arrays during schema validation.

- implement `JsonCollectionEqualityComparer` to compare JSON arrays with customized way. You can refer to existing `JsonCollectionEqualityComparer` implementation classes.