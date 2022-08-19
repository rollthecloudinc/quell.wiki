Bidirectional hybrid cloud architecture where neither the app client nor api own the relationship to the vendor.

* duid = browser app
* vertigo = serverless api

```mermaid
flowchart TB
druid-->aws
druid-->github
druid-->vertigo
vertigo-->aws
vertigo-->azure
vertigo-->github
```