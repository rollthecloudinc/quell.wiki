This document describes the use of wepback 5 module federation to accelerate the feature rich sustainable web. 

https://webpack.js.org/concepts/module-federation/

The below demos are built on the back of angular architects module federation articles and experiments.

https://www.angulararchitects.io/en/aktuelles/the-microfrontend-revolution-part-2-module-federation-with-angular/

This is the angular architects workflow designer showcasing module federation with 2 separate modules each with 2 components.

https://demo.druidcloud.io/workflow-designer-v2

This is the editor that is used to configure that page and load the outside apps.

https://demo.druidcloud.io/workflow-designer-v2/manage

![FD06E431-D39B-43B3-813D-0DAD0DE33AD8](https://user-images.githubusercontent.com/73197190/188744099-04f8dbe8-3b1b-4f10-8581-8e3a7911b1f2.png)

This showcases loading of federated module that shares a plugin manager service and adds a new plugin.

https://demo.druidcloud.io/tractorbeam-test-v3 

This is the editor for that page. 

https://demo.druidcloud.io/tractorbeam-test-v3/manage

![0A968545-E399-4790-AE69-C84E907DFBF4](https://user-images.githubusercontent.com/73197190/188744618-cb30978e-365f-4197-92d0-7d1f98f52654.png)
![7EEA8973-03B4-4D3A-BADE-9A92F114BC33](https://user-images.githubusercontent.com/73197190/188744623-0d44349d-a736-4294-8b90-94b8d14edf5d.png)

This is the repo with workflow designer adapted for compatibility with our micro frontend orchestration platform Druid.

https://github.com/rollthecloudinc/workflow-designer

When the shell app is updated with any new lib versions that are also used inside the micro frontend repos those must also be updated to match. We are actively considering ways to automate updates of micro frontends when new versions of our libraries are published. Right now the package.json is updated manually.

This all leads to having as many devs working on as many extensions in parallel as we wish without needing to modify core code. Instead devs will build extensions in completely separate repos and deploy those  extensions as GitHub pages websites. Once deployed as a GitHub pages site site builders than load available extensions into the app shell dynamically with no code inside the editor to build modern sustainable web pages at rapid pace. This is the engine that will power our vision of a feature rich, collaborative, inclusive, low energy, low code sustainable suite of websites.