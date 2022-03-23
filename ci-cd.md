ng-druid/platform continues to live on github. Setup actions to publish new versions of libs automatically.

ipe source is hosted on aws code deploy repo. This will make it easy to kick off processes that publish rendered pages to s3.

ALL druids are hosted on aws code deploy. Makes it easy to integrate with existing dev tools on aws and ci/cd features.

Need to look at pricing model for this.

platform, extensions stay on github. Including github for hosting packages for now. I don't really see why we need to move to aws artifacts to host libs. That just seems counter productive considering the packages are public anyway.

Instead of hosting sites on github as pages repo which is limited. Move COMPLETELY to aws s3 + cloudfront hosting. This includes the potential to route dynamic pages which have not been pre-rendered to lambda@edge running server-side.

AWS code pipline will be used to pre-render panel pages and deploy. Pipelines cost $1 per month. So keep that in mind.

There is also the other possibility of placing all druids in gitlab instead.

* github -> druid libs and packages
* aws -> (optional) aws s3 + cloudfront w/ dynamic rendering using edge functions
* gitlab -> druids -> even hosted as pages

I think it depends on aws developer tools cost.

render page -> upload / replace object HTML on s3 -> invalidate object in cloudfront