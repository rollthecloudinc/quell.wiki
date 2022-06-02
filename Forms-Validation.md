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

At the moment golang validator is good enough when code can be modified like in the case of building zingurus and classifieds. However, for users that are creating forms on the fly through the editor JSON schema or a plugin system will be needed. When implementing the plugin system the problem becomes converting the plugin structure to something that could be validated on the server. For this reason JSON schema is favored since the javascript JSON schema validator can be used both on client and server.