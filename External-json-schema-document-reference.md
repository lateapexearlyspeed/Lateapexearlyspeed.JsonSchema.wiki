## External json schema document reference

Besides of internal sub schema resource reference (inside current json schema document) support automatically, implementation supports external schema document reference support by:

- local schema text
```csharp
var jsonValidator = new JsonValidator(jsonSchema);
string externalJsonSchema = File.ReadAllText("schema2.json");
// The second argument is the retrieval URI of the external document. It is used as the document's base URI when it has no "$id" (or to resolve a relative "$id"),
// and the document can be referenced by "$ref" through it. It can be omitted only when the external document has an absolute "$id".
jsonValidator.AddExternalDocument(externalJsonSchema, new Uri("http://example.com/schema2.json"));
ValidationResult validationResult = jsonValidator.Validate(instance);
```

- remote schema url (library will retrieve actual schema content by access network)
```csharp
var jsonValidator = new JsonValidator(jsonSchema);
await jsonValidator.AddHttpDocumentAsync(new Uri("http://this-is-json-schema-document"));
ValidationResult validationResult = jsonValidator.Validate(instance);
```
The requested URL is also used as the retrieval URI of the retrieved document, so the document does not need to have an `$id`.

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
            // Pass baseUri as retrieval URI so the registered document can be found by it, even if the document has no "$id"
            externalSchemaRegistry.Register(File.ReadAllText(filePath), baseUri);
        }
    }
}
```
The populator is called only once per base URI — the result is cached in the validator's global resource registry.

### Retrieval URI

The optional `retrievalUri` parameter of `AddExternalDocument(...)` and `ExternalSchemaRegistry.Register(...)` is the URI from which the external document is retrieved:

- It must be an absolute URI without fragment.
- If the document has no `$id`, the retrieval URI is the document's base URI. If the document has a relative `$id`, the `$id` is resolved against it.
- The document can be referenced (e.g. by `$ref`) through the retrieval URI. If the document's absolute `$id` is different, it can be referenced through that `$id` too.
- If `retrievalUri` is null, the document can only be referenced through its absolute `$id`.