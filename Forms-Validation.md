This document will discuss options for validating forms.

## Libraries

These are other projects that can be leveraged for validation.

JSON Schema:
* https://ajv.js.org/guide

## Thoughts

Validation can be done using

* json schema
* custom validation plugins

Could also mix and match these via plugin system.

The persistence dialog could have a textarea for adding a JSON schema. Each form element panel could also have this. All of the nested form element validators could be merged with the top level schema using nested json schemas. This would provide a way to validate the form both on the server and client but not in a way easy using an Angular reactive validator. To do that each property would need to be broken down into independent validators with specific error messages.