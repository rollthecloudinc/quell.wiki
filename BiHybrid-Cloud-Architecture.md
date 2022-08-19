Bidirectional hybrid cloud architecture where neither the app client nor api own the relationship to the vendor.

App Breakdown

* duid = browser app
* vertigo = serverless api

Lines of Communication

* druid to aws is a secure line of communication via zero-trust signed requests.
* druid to github is an unsecure line of communication via access to content published through pages sites.
* vertigo communicates with aws securely using internal credential provider.
* vertigo communicates with github securely using access token
* vertigo communicates with azure securely using security token.
* When required druid communicates with vertigo securely using jwt.
* User authentication is managed by aws cognito.

```mermaid
flowchart TB
druid-->aws
druid-->vertigo
druid-->github
vertigo-->aws
vertigo-->azure
vertigo-->github
```