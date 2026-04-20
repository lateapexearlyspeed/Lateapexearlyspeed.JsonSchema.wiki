## Validation Output

This library supports 2 output format by configuring `JsonSchemaOptions.OutputFormat`:

- **FailFast** (default): Indicates that only first failed validation node found out will be returned. This will enable **fast-fail** pattern (eg. one of the cases is when one failed validation keyword is found, it may skip follow-up keywords validation inside same json schema)

- **List**: Indicates that all failed validations will be returned

When validation failed, you can check detailed error information by:

- **IsValid**: As summary indicator for passed validation or failed validation.

- **ValidationErrors**: all failed validation nodes during validation. If `JsonSchemaOptions.OutputFormat` is set to `OutputFormat.FailFast`, this will contain only first found failed validation node. In every validation error node:

  - **ErrorMessage**: the specific wording for human readable message

  - **Keyword**: current keyword when validation failed

  - **ResultCode**: The specific error type when validation failed

  - **InstanceLocation**: The location of the JSON value within the instance being validated. The value is a [JSON Pointer](https://datatracker.ietf.org/doc/html/rfc6901).

  - **RelativeKeywordLocation**: The relative location of the validating keyword that follows the validation path. The value is a [JSON Pointer](https://datatracker.ietf.org/doc/html/rfc6901), and it includes any by-reference applicators such as "$ref" or "$dynamicRef", e.g.:
    ```
    /properties/width/$ref/minimum
    ```

  - **SubSchemaRefFullUri**: The absolute, dereferenced location of the validating keyword when validation failed. The value is a full URI using the canonical URI of the relevant schema resource with a [JSON Pointer](https://datatracker.ietf.org/doc/html/rfc6901) fragment, and it doesn't include by-reference applicators such as "$ref" or "$dynamicRef" as non-terminal path components, e.g.:

    ```
    https://example.com/schemas/common#/$defs/count/minimum
    ```

  - **SchemaResourceBaseUri**: The absolute base URI of referenced json schema resource when validation failed, e.g.:
    ```
    https://example.com/schemas/common
    ```