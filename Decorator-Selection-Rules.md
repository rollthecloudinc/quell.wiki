Decorator Selection Rules allow multiple decorator panel pages (layouts) to coexist and automatically select the appropriate one **based on route‑level conditions**.

This system is designed for applications that need:

- Different layouts for different parts of the site  
- Priority-based layout selection  
- Rule-driven switching based on URL, params, or merged contexts  
- Full editor UI support through the Selection dialog  

---

## 🔎 What Is a Decorator Panel Page?

A **decorator panel page** is a special page whose purpose is to *wrap* content rather than act as standalone content.

You mark a page as a decorator by giving it a `path` value of:

```
*
```

This prevents Angular from navigating directly to it and tells the router that it should be used as a **layout wrapper**.

---

## ⚡Why Selection Rules?

When you have **multiple decorator pages**, you need to determine which one applies to the current route.

For example:

| Route | Desired Decorator |
|-------|-------------------|
| `/admin/*` | Admin Layout |
| `/account/*` | Account Layout |
| `/public/*` | Public Layout |

Selection Rules provide this logic.

---

# 🧠 How Selection Rules Work

Each decorator page can optionally define a **SelectionFormPayload**:

```
selection:
  priority: number
  rule: NgRuleSet (query-builder rules)
```

### Priority
- Higher priority wins
- Priority breaks ties when multiple decorators match

### Rule
- Expressed using the ngx-angular-query-builder
- Evaluated against **router-level InlineContexts**

### No Rule?
If a decorator has **no rule**, it is treated as a match.

This allows defining a “default layout”.

---

# 🧩 How Rules Are Evaluated

The router collects all decorator pages (`path === '*'`) and evaluates them:

1. Load router-level contexts  
2. For each decorator:
   - If rule is undefined → match = true
   - Else → evaluate the rule via `RulesResolverService`
3. Filter to matching decorators
4. Sort by priority (desc)
5. If still tied → take the first defined in storage
6. Router activates that decorator for the current page

If **no decorator matches**, the page is rendered without one.

---

# ⚙️ Router Behavior

This logic is implemented inside `PanelPageRouterComponent`.

### Example Decision Flow

```
Decorators found: 3

Evaluate rules:
- AdminLayout → rule = match
- UserLayout  → rule = match
- PublicLayout → rule = no match

Priority:
- AdminLayout = 100
- UserLayout = 50

Winner:
AdminLayout
```

---

# 🛠 Adding Selection Rules in the Editor

Users can open the **Selection Rules dialog** via:

```
onSelectionClick()
```

Inside the dialog:

- Define rule using Query Builder
- Define priority
- Save to page model

Selection rules are stored in:

```
PanelPage.selection
```

---

# 📌 Example Rule

> “Apply this decorator when route path starts with `/admin`”

Query Builder configuration:

```
_field: _route.path
_operator: contains
_value: "/admin"
```

---

# 📦 Data Model

```ts
export class SelectionFormPayload {
  priority?: number;
  rule?: NgRuleSet;
}
```

Stored on `PanelPage.selection`.

---

# ✔ Fallback Behavior

If:

- No decorators exist → no decorator applied
- Decorators exist but none match → no decorator applied
- One matches → use it
- Multiple match → highest priority wins
- Equal priority → first in list wins

---

# 🧪 Rule Evaluation at Runtime

Rules are evaluated using:

```
RulesResolverService.evaluate(rule, routerContexts)
```

where `routerContexts` include:

- Route params
- Route data
- Query params
- Any resolved InlineContexts

---

# 🎯 Summary

Decorator Selection Rules add dynamic, rule-driven layout selection to Panel Pages.

You get:

- Rule-based layout switching
- Priority-based conflict resolution
- Default layouts (no rule)
- Full editor support
- Integrated router behavior
- Zero breaking changes to existing pages

---