Bidirectional hybrid cloud architecture where neither the client nor server own the relationship to the vendor.

* duid = browser app
* verti-go = serverless api

```mermaid
flowchart TB
druid-->vertigo
vertigo-->aws
vertigo-->azure
vertigo-->github
```