### Documentation for Angular CRUD Library

---

### Table of Contents

1. **Introduction**
2. **Installation**
3. **Overview**
4. **Key Concepts**
   - CRUD Operations
   - Adaptor Plugins
   - Datasource Management
5. **Core Components**
   - `CrudModule`
   - `CrudAdaptorDatasourceComponent`
   - `CrudAdaptorDatasourceFormComponent`
6. **Key Services**
   - `CrudAdaptorPluginManager`
   - `CrudDataHelperService`
   - `CrudDataService`
7. **Usage**
   - Manage CRUD Plugins and Datasources
   - Define CRUD Operations
   - Query and Persist Data
8. **API Reference**
9. **Examples**
10. **Testing**

---

### 1. Introduction

The Angular CRUD Library provides tools for performing CRUD (Create, Read, Update, Delete) operations in Angular applications. It allows developers to manage data dynamically, configure plugins for flexible CRUD workflows, and integrate with NgRx to simplify state management.

---

### 2. Installation

Install the library and its dependencies:

```bash
npm install @rollthecloudinc/plugin @rollthecloudinc/attributes @rollthecloudinc/datasource @rollthecloudinc/context @rollthecloudinc/durl @rollthecloudinc/dparam uuid rxjs zone.js
```

---

### 3. Overview

The CRUD Library helps developers streamline CRUD operations in Angular applications, providing dynamic workflow configuration via plugins, datasources, and adapters.

#### Features:
- Plugin-based CRUD workflow configuration.
- Datasource management and dynamic editing using Angular Material.
- NgRx integration for state-based operation management.
- Plugin extensibility and reusable component architecture.

---

### 4. Key Concepts

#### 4.1 CRUD Operations

CRUD operations (`create`, `read`, `update`, `delete`) are the building blocks for dynamic data management in applications. This library encapsulates these operations and extends them with querying capabilities using plugins.

#### 4.2 Adaptor Plugins

Adaptor plugins (`CrudAdaptorPlugin`) represent flexible entities with CRUD operation support. Plugins allow developers to define customized workflows for handling operations.

#### 4.3 Datasource Management

Datasources encapsulate plugin configurations and settings necessary for fetching and managing data. The `CrudAdaptorDatasource` model provides a way to configure options and parameters for data workflows.

---

### 5. Core Components

#### `CrudModule`

The `CrudModule` integrates all components, services, and plugins necessary for CRUD workflows. It initializes and registers plugins dynamically.

---

#### `CrudAdaptorDatasourceComponent`

The `CrudAdaptorDatasourceComponent` acts as a wrapper for datasource configuration. It integrates with forms and uses the `CrudAdaptorDatasourceFormComponent` for detailed configuration.

---

#### `CrudAdaptorDatasourceFormComponent`

The `CrudAdaptorDatasourceFormComponent` provides a reactive form for configuring a datasource. It supports:
- Dynamic plugin selection.
- Configuration of datasource options and parameters.
- Validation and form control lifecycle management.

---

### 6. Key Services

#### `CrudAdaptorPluginManager`

The `CrudAdaptorPluginManager` dynamically manages adaptor plugins. It provides methods for registering plugins and retrieving plugin definitions.

---

#### `CrudDataHelperService`

The `CrudDataHelperService` processes plugin configurations and evaluates CRUD operations. It supports:
- Executing operation workflows (`create`, `update`, `delete`, `query`).
- Managing collections and caching query results for efficiency.
- Building query rules dynamically based on configurations.

---

#### `CrudDataService`

The `CrudDataService` integrates CRUD workflows with NgRx data services for state management, supporting operations like:
- Adding, updating, and deleting entities.
- Querying collections or entities by ID.
- Resolving datasource metadata dynamically.

---

### 7. Usage

#### 7.1 Manage CRUD Plugins and Datasources

Use the `CrudAdaptorPluginManager` to register plugins and retrieve definitions dynamically.

Example:
```typescript
import { CrudAdaptorPluginManager } from './services/crud-adaptor-plugin-manager.service';

constructor(private pluginManager: CrudAdaptorPluginManager) {}

ngOnInit() {
  this.pluginManager.pluginDef().subscribe(plugin => {
    console.log('Available Plugin:', plugin);
  });
}
```

---

#### 7.2 Define CRUD Operations

Leverage the `CrudAdaptorPlugin` to define workflows for CRUD operations.

Example:
```typescript
const plugin = new CrudAdaptorPlugin({
  id: 'example_plugin',
  create: ({ object, identity }) => {
    return of({ success: true, entity: object });
  },
  update: ({ object, identity }) => {
    return of({ success: true, entity: object });
  },
  delete: ({ object, identity }) => {
    return of({ success: true });
  }
});
```

---

#### 7.3 Query and Persist Data

Use the `CrudDataHelperService` to query or persist data dynamically.

Example (Querying Data):
```typescript
import { CrudDataHelperService } from './services/crud-data-helper.service';

constructor(private dataHelper: CrudDataHelperService) {}

ngOnInit() {
  const plugins = { example_plugin: { plugin: 'crud_adaptor', params: {} } };
  this.dataHelper.evaluateCollectionPlugins({ query: 'name=Example', plugins, op: 'query' }).subscribe(data => {
    console.log('Queried Data:', data);
  });
}
```

---

### 8. API Reference

#### Classes

- **`CrudAdaptorPlugin`**: Defines a plugin for managing CRUD operations.
- **`CrudAdaptorDatasource`**: Represents datasource settings for a plugin.
- **`CrudDataService`**: Extends NgRx data services for managing entity collections.
- **`CrudEntityMetadata`**: Represents entity metadata with CRUD configurations.

#### Components

- **`CrudAdaptorDatasourceComponent`**: Wraps datasource settings within a form.
- **`CrudAdaptorDatasourceFormComponent`**: Form for configuring datasource settings.

#### Services

- **`CrudAdaptorPluginManager`**: Manages CRUD adaptor plugin definitions.
- **`CrudDataHelperService`**: Evaluates CRUD operations and plugin configurations.

---

### 9. Examples

#### Example 1: Configure CRUD Adaptor Plugin

```typescript
import { CrudAdaptorPlugin } from './models/crud.models';
import { Param } from '@rollthecloudinc/dparam';
import { of } from 'rxjs';

const plugin = new CrudAdaptorPlugin({
  id: 'example_plugin',
  create: ({ object, identity, params }) => {
    console.log('Creating Object:', object, params);
    return of({ success: true, entity: object });
  },
  update: ({ object, identity, params }) => {
    console.log('Updating Object:', object, params);
    return of({ success: true, entity: object });
  },
});
```

---

#### Example 2: Query Datasource with CRUD Configurations

```typescript
import { CrudDataHelperService } from './services/crud-data-helper.service';

constructor(private dataHelper: CrudDataHelperService) {}

queryData() {
  const plugins = { example_plugin: { plugin: 'crud_adaptor', params: { filter: new Param({ flags: [], mapping: { type: 'static', value: 'active' } }) } } };
  this.dataHelper.evaluateCollectionPlugins({ query: 'status=active', plugins, op: 'query' }).subscribe(data => {
    console.log('Queried Results:', data);
  });
}
```

---

### 10. Testing

#### Example: Test CRUD Adaptor Plugin Manager

```typescript
import { CrudAdaptorPluginManager } from './services/crud-adaptor-plugin-manager.service';

describe('CrudAdaptorPluginManager', () => {
  let pluginManager: CrudAdaptorPluginManager;

  beforeEach(() => {
    pluginManager = new CrudAdaptorPluginManager(/* dependencies */);
  });

  it('should retrieve plugin definitions', () => {
    pluginManager.pluginDef().subscribe(def => {
      expect(def.name).toEqual('crud_adaptor');
    });
  });
});
```

---

### Conclusion

The Angular CRUD Library simplifies CRUD workflows by providing customizable plugins, dynamic datasource management, and integrated query handling. It is perfect for applications requiring robust CRUD operations with extensible configurations.

For further assistance, contributions, or feature requests, please reach out!