Bidirectional hybrid cloud architecture where neither the app client nor api own the relationship to the vendor.

App Breakdown

* duid = browser app
* vertigo = serverless api

```mermaid
flowchart TB
browser-->staticwebapps
staticwebapps-->browser
browser-->cognito
browser-->opensearch
browser-->s3
browser-->pages
pages-->browser
browser-->vertigo
vertigo-->cognito
vertigo-->opensearch
vertigo-->s3
vertigo-->graphql
subgraph azure
staticwebapps
end
subgraph aws
cognito
opensearch
s3
end
subgraph github
graphql
pages
end
```

Lines of Communication

* druid to aws is a secure line of communication via zero-trust signed requests.
* druid to github is an unsecure line of communication via access to content published through pages sites.
* vertigo communicates with aws securely using internal credential provider.
* vertigo communicates with github securely using access token
* vertigo communicates with azure securely using security token.
* When required druid communicates with vertigo securely using jwt.
* User authentication is managed by aws cognito.