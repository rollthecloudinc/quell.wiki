core modules

These are modules or base modules (collection like aw*) that provide key functionality and in many cases can be used mostly independent of many other druid modules. This will lay the ground work for dedicates pages for each of these features/categories.

There should also be a page discussing key contributed modules like NgRx and patterns.

# Security

Modules that provide critical security capabilities.

## Auth

* auth
* odic

# Extensibility

Modules that play a key role in external programmatic customization without hacking core.

## Plugin

* plugin

## Context

* context

## Meta Fields

* attributes

## Parsing

* dparam
* durl
* token

# Routing

Modules responsible for routing requests to the appropriate module and component.

## Alias

* alias

Implementations:

* pagealias
* alienalias

# Persistence

Modules that save data.

## Refinery

* refinery

Implementations:
* crud

## Crud

* crud

Implementations
* aws3
* awos
* rest

# Search

Modules that search data.

## Datasource

* datasource

Implementations:
* transform
* crud
* loop
* rest

# Storage

Modules that provide data stores.

## AWS

* awcog
* awos
* aws3

# Orchestration

## Module Federation

Modules that facilitate using Druid as a shell and embedding independent applications and modules.

* alienalias
* outsider
* tractorbeam

# Publishing

Modules that make it possible for site builders to create Angular pages without coding.

## PanelPage

* panels
* render
* panelpage
* editablepane
* pages
* pagealias
* layout