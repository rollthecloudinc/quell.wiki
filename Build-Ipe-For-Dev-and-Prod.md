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
