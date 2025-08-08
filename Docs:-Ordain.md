### Documentation for Angular Ordain Library

---

### Table of Contents

1. **Introduction**
2. **Installation**
3. **Overview**
4. **Key Concepts**
   - Validation Plugins
   - Validation Parameters
   - Validators and Forms
5. **Core Components and Directives**
   - `OrdainModule`
   - `ValidationEditorComponent`
   - `ValidationValidatorComponent`
   - `ValidationParamsEditorComponent`
   - `DefaultValidationError`
   - `ValidationRendererHostDirective`
6. **Key Services**
   - `ValidationPluginManager`
   - `FormsValidationUtils`
7. **Usage**
   - Creating and Registering Validation Plugins
   - Configuring Validation Parameters
   - Validating Forms Dynamically
8. **API Reference**
9. **Examples**
10. **Testing**

---

### 1. Introduction

The Angular **Ordain Library** provides advanced tools for managing validation rules, building reusable validation plugins, and dynamically creating form validators. The library supports dynamic parameterized validation, error message customization, and integration with existing Angular forms.

---

### 2. Installation

Install the library along with its dependencies:

```bash
npm install @rollthecloudinc/plugin @rollthecloudinc/attributes @rollthecloudinc/dparam @rollthecloudinc/material @rollthecloudinc/utils rxjs zone.js
```

---

### 3. Overview

The Ordain Library simplifies form validation in Angular applications with its extensible plugin-based validator system. It provides components for editing, rendering, and managing validation rules in forms. The library delivers validation logic through plugins, which can be dynamically managed and reused.

#### Features:
- Customizable validation plugins for specific validation logic.
- Support for dynamic parameters, validation settings, and context resolution.
- Declarative support for error messaging using templates or tokenized strings.
- Extensible structure for integration into any reactive/form-based Angular workflow.

---

### 4. Key Concepts

#### 4.1 Validation Plugins

Validation plugins are modular entities (`ValidationPlugin`) designed to encapsulate validation logic. These plugins can:
- Define the validation logic.
- Bind to dynamic parameters.
- Provide custom error messages.

Validation plugins can be dynamically added or discovered by the `ValidationPluginManager`.

---

#### 4.2 Validation Parameters

Validation parameters (`ValidationValidatorSettings`) allow plugins to define dynamic conditions. These parameters can be serialized, passed at runtime, and rebuilt using services like `FormsValidationUtils`.

Example:
- Ensuring a field value matches a specific pattern.
- Setting a minimum or maximum length for input values.

---

#### 4.3 Validators and Forms

Validators are applied to form controls dynamically:
- **ValidationEditorComponent**: Manage multiple validators for a form.
- **ValidationValidatorComponent**: Configure a single validator with a plugin.
- **ValidationParamsEditorComponent**: Manage dynamic parameters for a validator.

These components work together to provide a structured way to integrate dynamic validations into forms.

---

### 5. Core Components and Directives

#### `OrdainModule`

The `OrdainModule` is the entry point to the library, providing:
- Validation components: `ValidationEditorComponent`, `ValidationValidatorComponent`, `ValidationParamsEditorComponent`.
- Default validation error display: `DefaultValidationError`.
- Directive for rendering plugin components: `ValidationRendererHostDirective`.

The module also imports dependencies needed for forms and dynamic plugin rendering.

---

#### `ValidationEditorComponent`

The `ValidationEditorComponent` manages multiple validators for a form. It allows dynamic addition, deletion, and configuration of validations.

---

#### `ValidationValidatorComponent`

The `ValidationValidatorComponent` handles the configuration of a single validation rule. It dynamically integrates form-control validation parameters using plugins.

---

#### `ValidationParamsEditorComponent`

`ValidationParamsEditorComponent` allows configuration of parameters for a validator, displaying and managing dynamic settings via reactive forms.

---

#### `DefaultValidationError`

The `DefaultValidationError` component renders validation error messages dynamically based on validators and their contexts.

---

#### `ValidationRendererHostDirective`

This directive (`druidValidationRendererHost`) dynamically adds plugin editor components to the DOM.

---

### 6. Key Services

#### `ValidationPluginManager`

The `ValidationPluginManager` dynamically registers and manages validation plugins, offering functionality for:
- Discovering built-in validators (`CoreValidationDiscovery`).
- Dynamically loading plugins using the `PluginLoaderService`.

---

#### `FormsValidationUtils`

Service for resolving runtime contexts, serializing validation parameters, and rebuilding form controls dynamically with validators.

---

### 7. Usage

#### 7.1 Creating and Registering Validation Plugins

Define a custom validation plugin:

```typescript
import { ValidationPlugin } from './models/validation.models';
import { Validators } from '@angular/forms';
import { of } from 'rxjs';

const emailValidationPlugin = new ValidationPlugin({
  id: 'email',
  title: 'Email Validation',
  errorMessage: 'Please enter a valid email address',
  editor: ValidationEditorComponent, // Optional
  builder: ({ serialized }) =>
    of((control) => of(Validators.email(control)))
});

// Register the plugin via the ValidationPluginManager:
this.pluginManager.register(emailValidationPlugin);
```

---

#### 7.2 Configuring Validation Parameters

Use the `ValidationValidatorComponent` alongside the `ValidationParamsEditorComponent` for parameterized validation rules.

Example (HTML):

```html
<druid-ordain-validation-validator [(ngModel)]="validationRule" [contexts]="contexts"></druid-ordain-validation-validator>
```

Example (Dynamic Parameter Configuration for Min/Max Validators):

```typescript
const minValidator = new ValidationPlugin({
  id: 'min',
  title: 'Minimum Value',
  errorMessage: 'Value is below the minimum of [min]',
  builder: ({ v }) =>
    this.formsValidationUtils.resolveParams(v).pipe(
      map((p) => Validators.min(+p.min))
    )
});
```

---

#### 7.3 Validating Forms Dynamically

Apply a dynamically configured plugin to a form:

Example:
```typescript
const formGroup = this.fb.group({
  age: ['', Validators.required]
});

// Apply dynamic validator
this.pluginManager.getPlugin('min').subscribe(plugin => {
  const minValidator = plugin.builder({ v: { paramSettings: { params: [{ min: 18 }] } } });
  formGroup.get('age').setValidators([minValidator]);
});
```

---

### 8. API Reference

#### Classes

- **`ValidationPlugin`**: Represents a validation module encapsulating logic, error handling, and configuration.
- **`ValidationValidator`**: Simplifies storing and binding validators to parameters.
- **`ValidationValidatorSettings`**: Manages parameterized settings for validation plugins.

#### Components

- `ValidationEditorComponent`: Editor for managing multiple validations.
- `ValidationValidatorComponent`: Editor for a single validation.
- `ValidationParamsEditorComponent`: Parameterized settings for validation plugins.
- `DefaultValidationError`: Handles error message rendering per context.

#### Directive

- **`ValidationRendererHostDirective`**: Directive for embedding editor components dynamically.

#### Services

- `ValidationPluginManager`: Plugin lifecycle management.
- `FormsValidationUtils`: Utility for serializing, building, and assigning validators dynamically.

---

### 9. Examples

#### Example 1: Building a Validator with Parameters

```typescript
import { Validators } from '@angular/forms';

const minLengthValidator = new ValidationPlugin({
  id: 'min_length',
  title: 'Min Length',
  errorMessage: 'Minimum length is [minLength]',
  builder: ({ v }) =>
    this.formsValidationUtils.resolveParams(v).pipe(
      map(params => Validators.minLength(params.minLength))
    )
});
```

#### Example 2: Apply Validators Dynamically to a Form

```typescript
constructor(private pluginManager: ValidationPluginManager) {}

ngOnInit() {
  const form = this.fb.group({
    password: ['', Validators.required]
  });

  this.pluginManager.getPlugin('min_length').subscribe(plugin => {
    const customValidator = plugin.builder({
      v: { paramSettings: { params: [{ minLength: 8 }] } }
    });
    form.get('password').setValidators([customValidator]);
  });
}
```

---

### 10. Testing

#### Example: Test Validation Plugin Manager

```typescript
import { ValidationPluginManager } from './services/validation-plugin-manager.service';

describe('ValidationPluginManager', () => {
  let pluginManager: ValidationPluginManager;

  beforeEach(() => {
    pluginManager = new ValidationPluginManager(/* dependencies */);
  });

  it('should register a custom plugin', () => {
    const plugin = new ValidationPlugin({ id: 'test', title: 'Test Plugin' });
    pluginManager.register(plugin);
    pluginManager.getPlugin('test').subscribe(result => {
      expect(result.id).toBe('test');
    });
  });
});
```

---

### Conclusion

The Angular Ordain Library offers a flexible and extensible validation workflow for form-centric applications. With dynamic plugins and parameterized settings, it provides powerful tools to manage and enforce validation rules on any scale. 

For contributions or suggestions, please reach out to the development team.