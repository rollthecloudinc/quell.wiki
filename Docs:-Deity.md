### Documentation for Deity Angular Library

---

### Table of Contents

1. **Introduction**
2. **Installation**
3. **Overview**
4. **Core Components**
   - `EntityDatasourceComponent`
   - `EntityDataSourceFormComponent`
5. **Core Models**
   - `EntityDatasource`
6. **Factories**
   - `entityDatasourcePluginFactory`
   - `entityDataductPluginFactory`
7. **Key Services**
8. **Usage**
   - Registering Plugins
   - Working with Datasources
9. **API Reference**
10. **Examples**
11. **Testing**

---

### 1. Introduction

The Deity Angular Library provides a flexible and modular solution for interacting with datasources, particularly for dynamic entities. It is designed to simplify the management, binding, and querying of entity-based data. The library integrates seamlessly with Angular Forms and powerful external libraries like `@ngrx/data`, `@rollthecloudinc/datasource`, and others.

---

### 2. Installation

Install the library along with its required dependencies:

```bash
npm install deity @ngrx/data @rollthecloudinc/datasource @rollthecloudinc/context @rollthecloudinc/durl
```

---

### 3. Overview

The Deity library enables developers to define, interact with, and query datasources dynamically through customizable components, plugins, and factories. It is particularly useful when working with entity-based data where filtering, context extraction, and dynamic parameterization are required.

#### Features:
- **Datasource Integration**: Easily bind forms to datasources and fetch data dynamically.
- **Plugins**: Use `DatasourcePlugin` and `DataductPlugin` to interact with various data sources.
- **Declarative Form Controls**: Create advanced dynamic forms using `EntityDataSourceFormComponent`.
- **Entity Parameter Binding**: Extract and bind context parameters automatically from the query string.

---

### 4. Core Components

#### 4.1 `EntityDatasourceComponent`

`EntityDatasourceComponent` serves as a wrapper for binding settings and contexts with the `EntityDataSourceFormComponent`. It ties together form controls with the datasource configuration in an intuitive way.

**Selector**: `classifieds-ui-entity-datasource`

**Dependencies**:
- `ControlContainer` (Angular Forms)
- `AttributeValue` for managing serialized attributes.

```html
<classifieds-ui-entity-datasource
  [settings]="attributeValues"
  [contexts]="entityContexts">
</classifieds-ui-entity-datasource>
```

---

#### 4.2 `EntityDataSourceFormComponent`

`EntityDataSourceFormComponent` is a dynamic form component that facilitates the configuration and query of `EntityDatasource` objects. It supports Angular's `FormControl`, `Validator`, and `ControlValueAccessor` paradigms.

**Major Inputs**:
- `settings`: Array of serialized attributes for the entity.
- `contexts`: Array of context identifiers.

**Implemented Interfaces**:
- `ControlValueAccessor`: Syncs form control values with parent components.
- `Validator`: Provides form-level validation for `EntityDatasource`.

**Form Controls**:
- `entityName`: Name of the entity to query.
- `queryString`: Query string for filtering results.
- `params`: Parameters parsed dynamically from the query string.

---

### 5. Core Models

#### `EntityDatasource`

The `EntityDatasource` model is the central class for managing the entity configuration. It encapsulates the key attributes required for querying the datasource and supports serialization/deserialization of parameters.

**Properties**:
- `entityName` (string): Represents the name of the entity.
- `params` (Array<Param>): List of parameters used for fetching or filtering.
- `queryString` (string): Serialized query string for advanced filtering.

Example:
```typescript
const datasource = new EntityDatasource({
  entityName: 'product',
  queryString: 'category=electronics&price=<500',
  params: [new Param({ key: 'category', value: 'electronics' })]
});
```

---

### 6. Factories

#### 6.1 `entityDatasourcePluginFactory`

The `entityDatasourcePluginFactory` creates a `DatasourcePlugin` object that enables dynamic data fetching for entities. It facilitates the registration of plugins via `DatasourcePluginManager` and is highly customizable.

**Factory Signature**:
```typescript
export const entityDatasourcePluginFactory = (
  paramContextExtractor: ParamContextExtractorService,
  attributeSerializer: AttributeSerializerService,
  urlGenerator: UrlGeneratorService,
  es: EntityServices
): DatasourcePlugin;
```

---

#### 6.2 `entityDataductPluginFactory`

The `entityDataductPluginFactory` generates `DataductPlugin` instances for transferring data between datasources. This factory is ideal for scenarios requiring advanced data pipelines or workflows.

Example of `send` method:
```typescript
send(input: DuctdataInput): Observable<DuctdataOutput> {
  return of(new DuctdataOutput({}));
}
```

---

### 7. Key Services

#### `DatasourcePluginManager`

The `DatasourcePluginManager` registers and manages all `DatasourcePlugin` instances within the application. Plugins enable dynamic entity data interaction and customization.

Example:
```typescript
constructor(private pluginManager: DatasourcePluginManager) {}

ngOnInit() {
  const plugin = entityDatasourcePluginFactory(
    paramContextExtractorService,
    attributeSerializerService,
    urlGenerator,
    entityServices
  );

  this.pluginManager.register(plugin);
}
```

---

### 8. Usage

#### 8.1 Registering Plugins

Plugins can be registered via the module constructor, as seen in `DeityModule`.

```typescript
constructor(
  dpm: DatasourcePluginManager,
  ddpm: DataductPluginManager,
  paramContextExtractor: ParamContextExtractorService,
  attributeSerializer: AttributeSerializerService,
  urlGenerator: UrlGeneratorService,
  es: EntityServices
) {
  dpm.register(entityDatasourcePluginFactory(paramContextExtractor, attributeSerializer, urlGenerator, es));
  ddpm.register(entityDataductPluginFactory());
}
```

---

#### 8.2 Working with Datasources

To use datasource components effectively:
1. Bind the settings and context attributes.
2. Pass the `EntityDatasource` object to services for fetching or manipulating data.

Example:
```html
<classifieds-ui-entity-datasource-form
  [settings]="settings"
  [contexts]="contexts">
</classifieds-ui-entity-datasource-form>
```

---

### 9. API Reference

#### Classes

1. **`EntityDatasource`**
    - `entityName` (string)
    - `queryString` (string)
    - `params` (Array<Param>)

2. **`DatasourcePlugin`**
    - Methods: `fetch`, `editorOptions`, `getBindings`

3. **`DataductPlugin`**
    - Methods: `send`

---

### 10. Examples

#### Example: Basic Plugin Registration

```typescript
import { DatasourcePluginManager } from '@rollthecloudinc/datasource';

constructor(private pluginManager: DatasourcePluginManager) {}

ngOnInit() {
  const plugin = entityDatasourcePluginFactory(
    paramContextExtractorService,
    serializerService,
    urlGeneratorService,
    entityServices
  );
  this.pluginManager.register(plugin);
}
```

---

#### Example: Dynamic Form Feedback

```html
<form [formGroup]="formGroup">
  <classifieds-ui-entity-datasource-form
    formControlName="settings"
    [settings]="settings"
    [contexts]="contexts">
  </classifieds-ui-entity-datasource-form>
</form>
```

---

### 11. Testing

#### Example: Validate EntityDatasource Component

Create a unit test for `EntityDatasourceComponent`:

```typescript
describe('EntityDatasourceComponent', () => {
  let component: EntityDatasourceComponent;

  beforeEach(() => {
    component = new EntityDatasourceComponent(/* Dependencies */);
  });

  it('should bind settings and contexts correctly', () => {
    component.settings = [{ key: 'entityName', value: 'product' }];
    component.contexts = ['userContext'];
    expect(component.settings.length).toBe(1);
    expect(component.contexts.length).toBe(1);
  });
});
```

---

### Conclusion

The Deity Angular Library provides a robust and modular approach for managing datasources, particularly entity-driven data. Through intuitive components, plugins, and factories, developers can integrate dynamic data workflows in modern Angular applications efficiently.

For suggestions and contributions, feel free to submit issues or inquiries!