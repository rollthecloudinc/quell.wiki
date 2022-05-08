This document will outline how druid currently aligns with the green principles and actions that can be taken to make the platform even more green friendly based on these principles.

https://principles.green/principles/applied/n-tier/

# Optimize your network traffic

Reduce the amount of traffic your architecture creates per operation as well as the distance each request and response travels.

>> Consider using caching headers, which allows browser caches and proxy caches to have enough information to confidently cache static assets. Caching static assets at the browser or proxy level allows future requests for those assets to be handled by those caches and reduces network traffic to your application.

This is an area that could be improved. In some cases things are cached and others not. There are some usability concerns with this when it comes to updating panel pages on the fly. Aggressive caching strategies can result in stale content and frustration. The same is true for the automated panel pages and classes json files.

>> Consider using a CDN to distribute your application's static assets closer to the source of a request. This distribution of assets reduces the distance all requests for static assets has to travel over the network.

CDN is built into the architecture of druid at both data storage and hosting level. Data is stored in natural form using JSON on a CDN as a flat file. Media assets are also uploaded to a CDN for storage. Lastly, druid web experiences can be deployed as static sites on a CDN.

>> Where possible, reduce the size and optimize your bundles and static assets. Consider using compression and decompression for data you transmit over the network. Compression and decompression is usually takes less overall energy than transmitting uncompressed data over the network.

The original rest api in go compressed s3 json assets. However, this was abandoned when moving completely to in browser communication. I didn't have much luck finding a good client solution to uncompress compressed files fetched directly from s3.