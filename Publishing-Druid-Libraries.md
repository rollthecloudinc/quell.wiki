# Publishing to Local Repo

Add .npmrc file to project.

```text
//localhost:4873/:_authToken="XXXXXXX"
@ng-druid:registry=http://localhost:4873/
```

This is currently using a local repository for initial testing.

https://verdaccio.org/

# Build lib for prod

```bash
ng run {lib}:build:production
```

# Publish lib

```bash
npm publish dist/{lib}
```