The strategy for Druid and Nte0Web is to reduce the system boundaries of a website or app by removing as much unnecessary resources as possible This results in less energy consumption and reveals more accurate carbon measurement. The more stuff that can be rmeoved the easier it will be to have a true picture of the overall carbon / impact of the environment without resorting to simple flawed, generisized estimations. For example, a php website will always produce more carbon than a static website. However, this is not accounted for in any tools that I know of. The tools simple measure the html and origin but do not go beyond that to the specific back-end resources being used to generate pages.

## Hosting

* Preferred: Microsoft Azure Static web apps.
* Reason: renewable energy+offsets, Ease of deployment, flexibility, and grant coverage

Successful in establishing a continuous deployment pipeline that can be reused for all druids.

* ipe _(demos and regression testing druid core)_
* rtc _(basic static site guinnia pig)_
* spearhead _(skeleton/starter druid war chest)_

## Storage

At the moment the data structures that make up a renderable page configuration are stored as JSON documents on AWS s3. However, we have learned that there are increasingly more environment friendly solutions to object storage. Potentially even saving directly to the repo on Github rathe then storing separate on a CDN. This would completely eliminate the need for a CDN and AWS except for auth and search.

## Search

AWS open search. I don't see a better option.

## Auth

AWS Cognito

Exploring alternatives for master auth that provide better integration with other vendors like Okta. Okta also provides discounts for charities which is nice.