This document will explain how to build and deploy the ipe project to production. The document will also serve as a reference to deploy other independent projects using druid.

Clone github repo

```bash
git clone git@github.com:ng-druid/platform.git druid
```

Install npm dependencies
```bash
cd druid
npm install
```

Build druid core libraries

```
cd bin
chmod +x build.sh
./build.sh
```

Build client, server, and lambda application.
Replace xxx with cloudfront distribution for client assets.

```bash
ng run ipe:build --deployUrl="https://xxx.cloudfront.net/"
ng run ipe:server --deployUrl="https://xxx.cloudfront.net/"
ng run ipe:lambda:dev  --deployUrl="https://xxx.cloudfront.net/"
```
