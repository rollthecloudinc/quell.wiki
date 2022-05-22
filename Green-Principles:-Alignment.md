This document will outline how druid currently aligns with the green principles and actions that can be taken to make the platform even more green friendly based on these principles.

https://principles.green/principles/applied/n-tier/

# Optimize your network traffic

Reduce the amount of traffic your architecture creates per operation as well as the distance each request and response travels.

>> Consider using caching headers, which allows browser caches and proxy caches to have enough information to confidently cache static assets. Caching static assets at the browser or proxy level allows future requests for those assets to be handled by those caches and reduces network traffic to your application.

This is an area that could be improved. In some cases things are cached and others not. There are some usability concerns with this when it comes to updating panel pages on the fly. Aggressive caching strategies can result in stale content and frustration. The same is true for the automated panel pages and classes json files.

Instead of using the aws sdk to fetch panel pages from s3 panel pages can become part of build included as Angular assets. Once this is done panel page Flat json files would be indirectly cached.

This could be taken even further eliminating the request for the panel page json completely. The json could be included as physical typescript files with a static array of all panel pages.

This is probably the most optimal approach. Users will develop pages on dev and promote to prod which kicks of a build and deploy with the panel pages json embedded in the compiled JavaScript.

>> Consider using a CDN to distribute your application's static assets closer to the source of a request. This distribution of assets reduces the distance all requests for static assets has to travel over the network.

CDN is built into the architecture of druid at both data storage and hosting level. Data is stored in natural form using JSON on a CDN as a flat file. Media assets are also uploaded to a CDN for storage. Lastly, druid web experiences can be deployed as static sites on a CDN.

>> Where possible, reduce the size and optimize your bundles and static assets. Consider using compression and decompression for data you transmit over the network. Compression and decompression is usually takes less overall energy than transmitting uncompressed data over the network.

The original rest api in go compressed s3 json assets. However, this was abandoned when moving completely to in browser communication. I didn't have much luck finding a good client solution to uncompress compressed files fetched directly from s3.

# Increase your compute utilization

Update your workload distribution and compute resources so that you use less resources at a higher utilization. This reduces the amount of energy your compute resources spend in an idle state, or using energy without doing work.

>> If using virtual machines for compute resources and they have low utilization, consider reducing the size of those virtual machines to increase utilization. Smaller virtual machines with higher utilization usually use less energy than larger virtual machines with lower utilization given the same workload.

Druid does away will this less. Managing ec2 instances, kubernetes clusters its all a massive waste. Instead druid promotes cloud purity without middle men in between. This is one of key methodologies that enables web experiences to be built as light weight as possible. Instead a focus is placed on ui and user experience rather than building middle men to manage data management workflows.

>> Evaluate migrating your workload to a PaaS where possible. Typically, PaaS solutions are sized more appropriately for their workload and can run those workloads at a high utilization on their underlying compute resources.

Druid cloud will be a PaaS solution that enables a large ecosystem of independent web experiences to share the same cloud resources. In this way the energy cost of web experiences can be greatly reduced without sacrificing latency, availability, scalability, responsiveness.

>> Consider using auto-scaling or burst capabilities for your compute resources over statically allocating compute resources for maximum capacity at all times. These capabilities allow you to increase and decrease your compute resources based on demand while keeping the utilization high on those compute resources.

Druid promotes using alternative cloud friendly services. Ideally those that auto scale and/or serverless. Services like Athena are being considered in place of Open Search considering its serverless nature. However, open search that runs on ec2 instances is still a very powerful search solution that is difficult to overlook and still aligns with the green software based its scalability between multiple independent apps.

>> If you have many logical layers in a physical tier, consider increasing your physical tiers and reorganizing where your logical layers run. The increased physical tiers with a more granular organization of logical layers allows you more flexibility to scale the logical layers independently. This flexibility allows you to keep utilization high on your compute resources and avoid idle logical layers.

Responsible use of cloud resources ideally serverless.

# Optimize your database

Optimizing which database you use as well as how the data is stored can reduce the energy used to run the database as well decrease idle time waiting for queries to complete.

>> Ensure you are using the best database for interacting with your data set. For example, if you are running many relational queries on your data set, a relational database is better suited and likely more efficient to use than NoSQL database.

Druid does away with draconian clunky relational databases and the inefficient queries closely tied to that architecture at scale.

>> If no single database is designed to handle all the ways you interact with you data set, consider keeping redundant copies of your data in different databases and using each database for the subset of interactions best suited for that database.

Druid embraces this philosophy as it relates to leveraging aws cloud in-particular.

>> Consider using index if your database offers it.

No relational databases are currently directly supported unless integrating with custom rest api. However, druid takes a hard stand against relational databases.

Aws aurora is a serverless relational database compatible with MySQL that is worth exploration. This could be combined with app sync to enable secure graph queries in the browser directly.

>> Consider evaluating and optimizing your queries.

Considerations to follow.

>> Consider using a database cache. In some cases, caching can reduce redundant queries to the database and decrease energy usage by the database, especially for complex or compute-intensive queries.

Considerations to follow.