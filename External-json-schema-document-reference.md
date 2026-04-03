## External json schema document reference

Besides of internal sub schema resource reference (inside current json schema document) support automatically, implementation supports external schema document reference support by:

- local schema text
```csharp
var jsonValidator = new JsonValidator(jsonSchema);
string externalJsonSchema = File.ReadAllText("schema2.json");
jsonValidator.AddExternalDocument(externalJsonSchema);
ValidationResult validationResult = jsonValidator.Validate(instance);
```

- remote schema url (library will retrieve actual schema content by access network)
```csharp
var jsonValidator = new JsonValidator(jsonSchema);
await jsonValidator.AddHttpDocumentAsync(new Uri("http://this-is-json-schema-document"));
ValidationResult validationResult = jsonValidator.Validate(instance);
```
Http response result of remote schema will be cached globally, with configurable cache expiration time. See [more option](https://github.com/lateapexearlyspeed/Lateapexearlyspeed.JsonSchema/wiki/More-validation-options).

- dynamic registration during validation — provide an `IExternalSchemaDocumentPopulator` implementation to resolve and register an external schema automatically at the moment the validator first encounters an unregistered `$ref` target:
```csharp
var jsonValidator = new JsonValidator(jsonSchema)
{
    ExternalSchemaDocumentPopulator = new FileSystemSchemaPopulator()
};
ValidationResult validationResult = jsonValidator.Validate(instance);

// Sample IExternalSchemaDocumentPopulator implementation
public class FileSystemSchemaPopulator : IExternalSchemaDocumentPopulator
{
    // Called at validation time when a $ref target is not yet registered
    public void Populate(Uri baseUri, ExternalSchemaRegistry externalSchemaRegistry)
    {
        string filePath = baseUri.LocalPath;
        if (File.Exists(filePath))
        {
            externalSchemaRegistry.Register(File.ReadAllText(filePath));
        }
    }
}
```
The populator is called only once per base URI — the result is cached in the validator's global resource registry.