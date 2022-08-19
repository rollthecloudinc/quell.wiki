Bidirectional hybrid cloud architecture where neither the app client nor api own the relationship to the vendor.

* duid = browser app
* vertigo = serverless api

druid to aws is a secure line of communication via zero-trust signed requests.

```mermaid
flowchart TB
druid-->aws
druid-->vertigo
druid-->github
vertigo-->aws
vertigo-->azure
vertigo-->github
```