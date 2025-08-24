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