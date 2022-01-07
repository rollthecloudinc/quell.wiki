Many of the pieces needed for this are in open search. Identify the role each feature of open search dashboards plays and gaps not covered by open search features.

What role does the app state place in all this?
What role do dispatched events and side effects play?

Translate user experience to text as a user journey 

https://mermaid-js.github.io/mermaid/#/user-journey

Translate state mutations to state diagram(s)

https://mermaid-js.github.io/mermaid/#/stateDiagram

Consume text into open search to provide suite of insights.
Long term goal is to create a platform that can learn and evolve automatically using machine learning and ai.

## Log Structure

https://opensearch.org/docs/latest/observability/log-analytics/

* userId
* device
* location
* ip
* route
* pageId
* date

## Health Monitoring

* identify explicit errors and trace to origins
  * remote resource communication failures
    * http requests 500, 400, etc.
  * javascript errors, and warnings
* baseline performance and deviation detection
  * outgoing http requests
  * datasource operation duration 

### Targets
* global error handler
* datasources
* http requests

Every http request could be logged and pushed to s3. s3 provides cheap storage instead of clogging up open search with unnecessary data. When the data needs to be analyzed it can be loaded into elastic. In s3 there would be prefixes to create a hierarchy of calendar years. The date will be the primary top level facet to catalog the data. Other facets can be added using metadata attached to the s3 object.

## Experience Monitoring

* identify unusual behavior suspect to categories
  * bugs
  * hacking / security vulnerability

## Reporting / Insights

* Visualizations of experiences
  * Insights to understand how visitors interact with content.

## Trace Analytics

* https://opensearch.org/docs/latest/observability/trace/index/
* https://zipkin.io/pages/architecture.html

instrumentation for vue which can be used as a reference to create an angular interceptor.

https://github.com/elgris/zipkin-instrumentation-vue-resource

## Operational Panels

Elastic search can be exposed to organizations. Orgs will be able to see default reporting and build their own reports using collected data. This way I don't have to build anything. It is basically all provided by open search and with open search integration with cognito that has already been wired up this should be easy yet powerful.

This will only be available for subscriptions in the cloud. It will probably require using dedicated open search domains to be most efficient and secure.

https://opensearch.org/docs/latest/observability/operational-panels/

## Open Search

For cloud each domain / org needs aws account. Will need to automate creation of aws accounts and necessary resources.

Does it make sense to be using cloudwatch and xray in that case? - varability of costs based on amount of data being collected - traffic.
