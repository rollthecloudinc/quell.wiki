### Documentation for Angular Bridge Library

---

### Table of Contents

1. **Introduction**
2. **Installation**
3. **Overview**
4. **Key Concepts**
   - Bridge Plugins
   - Plugin Management
   - Dynamic Bridge Building
5. **Core Components**
   - `BridgeModule`
6. **Key Services**
   - `BridgeBuilderService`
   - `BridgeBuilderPluginManager`
   - `PublicApiBridgeService`
7. **Usage**
   - Registering Bridge Plugins
   - Building Bridges Dynamically
   - Extending Public APIs
8. **API Reference**
9. **Examples**
10. **Testing**

---

### 1. Introduction

The Angular Bridge Library provides a mechanism for dynamically building and managing bridges between different services, plugins, or APIs. Bridges facilitate extending public APIs, dynamically registering plugins, and creating runtime hooks for enhanced flexibility.

---

### 2. Installation

To install the library and its dependencies, run:

```bash
npm install @rollthecloudinc/plugin @rollthecloudinc/utils
```

Once installed, import the library into your Angular application.

---

### 3. Overview

The Bridge Library enables dynamic plugin management and bridge building for applications needing runtime extensibility. It provides utilities for:

- **Dynamic Bridge Plugins**: Customizable plugins for runtime bridge functionality.
- **Bridge Builder Services**: Automate the initialization and build process of defined bridges.
- **Public API Extensions**: Extend public APIs using bridge plugins.

#### Features:
- Dynamic plugin-based architecture for bridge building.
- Runtime plugin registration and orchestration.
- Public API extension mechanism via `BridgeBuilderPlugin`s.

---

### 4. Key Concepts

#### 4.1 Bridge Plugins

A `BridgeBuilderPlugin` is the core entity that encapsulates custom bridge logic. Plugins include methods for defining build logic and can dynamically extend APIs during runtime.

**Key Properties:**
- **`id`**: Unique identifier for the plugin.
- **`title`**: Human-readable name for the plugin.
- **`build()`**: Execution logic for building the bridge.

Example:
```typescript
const bridgePlugin = new BridgeBuilderPlugin<string>({
  id: 'example',
  title: 'Example Plugin',
  build: () => console.log('Building example bridge...'),
});
```

---

#### 4.2 Plugin Management

The library integrates `BridgeBuilderPluginManager` to register, retrieve, and manage `BridgeBuilderPlugin` instances dynamically. Plugins are orchestrated during runtime to build bridges using their `build()` logic.

---

#### 4.3 Dynamic Bridge Building

The library initiates bridge building during application loading or dynamically with the `BridgeBuilderService`. This service iterates through registered plugins and triggers their build logic.

---

### 5. Core Components

#### `BridgeModule`

The `BridgeModule` is the entry point of the library. It sets up the framework for dynamic bridge management, initializing registered plugins at runtime.

**Key Features:**
- Registers an initializer to build bridges at application startup.
- Dynamically registers plugins using `BridgeBuilderPluginManager`.

Example:
```typescript
import { BridgeModule } from '@rollthecloudinc/bridge';

@NgModule({
  imports: [BridgeModule],
})
export class AppModule {}
```

---

### 6. Key Services

#### `BridgeBuilderService`

`BridgeBuilderService` orchestrates the bridge building process by looping through registered plugins and executing their build methods.

**Responsibilities:**
- Fetch plugins from `BridgeBuilderPluginManager`.
- Execute each plugin’s build logic.
- Log bridge-building progress.

Example:
```typescript
constructor(private bridgeBuilder: BridgeBuilderService) {}

ngOnInit() {
  this.bridgeBuilder.build(); // Dynamically build bridges during initialization.
}
```

---

#### `BridgeBuilderPluginManager`

The `BridgeBuilderPluginManager` manages the lifecycle of bridge plugins. This includes plugin registration, retrieval, and orchestration.

**Responsibilities:**
- Register new bridge plugins.
- Retrieve registered plugins.
- Return definition metadata for bridge plugins.

Example:
```typescript
const plugin = new BridgeBuilderPlugin<string>({
  id: 'example',
  title: 'Example Plugin',
  build: () => console.log('Building example bridge...'),
});

this.pluginManager.register(plugin);
```

---

#### `PublicApiBridgeService`

The `PublicApiBridgeService` is a placeholder service for extending public APIs using bridge plugins. Plugins can dynamically attach methods or properties to this service during their `build()` phase.

Example:
```typescript
const plugin = new BridgeBuilderPlugin<string>({
  id: 'extendApi',
  title: 'API Extender',
  build: () => {
    PublicApiBridgeService.prototype['newMethod'] = () => console.log('New API method');
  },
});
```

---

### 7. Usage

#### 7.1 Registering Bridge Plugins

Bridge plugins can be registered dynamically during runtime using the `BridgeBuilderPluginManager`.

Example:
```typescript
constructor(private pluginManager: BridgeBuilderPluginManager) {}

ngOnInit() {
  const plugin = new BridgeBuilderPlugin<string>({
    id: 'example',
    title: 'Example Plugin',
    build: () => console.log('Building example bridge...')
  });

  this.pluginManager.register(plugin);
}
```

---

#### 7.2 Building Bridges Dynamically

Enable dynamic bridge building by invoking the `build()` method from the `BridgeBuilderService`.

Example:
```typescript
constructor(private bridgeBuilder: BridgeBuilderService) {}

ngAfterViewInit() {
  this.bridgeBuilder.build();
}
```

---

#### 7.3 Extending Public APIs

Extend the `PublicApiBridgeService` dynamically using plugins.

Example:
```typescript
const plugin = new BridgeBuilderPlugin<string>({
  id: 'publicApiExtender',
  title: 'API Extension',
  build: () => {
    PublicApiBridgeService.prototype['customMethod'] = () => console.log('Custom API logic');
  },
});

this.pluginManager.register(plugin); // Register plugin
```

---

### 8. API Reference

#### Classes and Interfaces

1. **`BridgeBuilderPlugin`**
   - Represents a bridge plugin for custom bridge logic.
   - Methods:
     - `build()`: Executes the plugin-specific bridge logic.
   
2. **`BridgeBuilderPluginManager`**
   - Manages plugin registration, retrieval, and orchestration.
   - Methods:
     - `register(plugin: BridgeBuilderPlugin)`: Registers a new plugin.
     - `getPlugins()`: Retrieves all registered plugins.

3. **`BridgeBuilderService`**
   - Dynamically builds bridges by iterating through registered plugins.
   - Methods:
     - `build()`: Orchestrates the building process.

4. **`PublicApiBridgeService`**
   - Injectable service for extending public APIs dynamically.

---

### 9. Examples

#### Example 1: Custom Bridge Plugin Registration

```typescript
const plugin = new BridgeBuilderPlugin<string>({
  id: 'myPlugin',
  title: 'My Custom Plugin',
  build: () => console.log('Executing custom plugin logic...')
});

this.pluginManager.register(plugin); // Register plugin
```

#### Example 2: Dynamic Bridge Building

```typescript
constructor(private bridgeBuilder: BridgeBuilderService) {}

ngOnInit() {
  this.bridgeBuilder.build(); // Build bridges during initialization
}
```

#### Example 3: Extending Public APIs

```typescript
const plugin = new BridgeBuilderPlugin<string>({
  id: 'extendApi',
  title: 'API Extender',
  build: () => {
    PublicApiBridgeService.prototype['newMethod'] = () => console.log('Extended API method');
  },
});

this.pluginManager.register(plugin);
```

---

### 10. Testing

#### Example: Testing Plugin Registration

```typescript
import { BridgeBuilderPluginManager } from './services/bridge-builder-plugin-manager.service';

describe('BridgeBuilderPluginManager', () => {
  let pluginManager: BridgeBuilderPluginManager;

  beforeEach(() => {
    pluginManager = new BridgeBuilderPluginManager(/* dependencies */);
  });

  it('should register and retrieve plugins', () => {
    const plugin = new BridgeBuilderPlugin({ id: 'test', title: 'Test Plugin' });
    pluginManager.register(plugin);
    const plugins = pluginManager.getPlugins();
    expect(plugins.has('test')).toBeTrue();
  });
});
```

---

### Conclusion

The Angular Bridge Library provides powerful capabilities for dynamic plugin management, public API extensions, and runtime bridge building. It is ideal for applications requiring extensible functionality and dynamic integration of features.

For contributions, questions, or bug reports, feel free to reach out!