![Logo](https://smeskey-github-prod.s3.amazonaws.com/projects/druid/github/sparkle_logo_v2.png)

## Summary

Sparkle is the metrics framework within the platform.

Sparkle is made up of a combination of of technologies ranging from cloud infrastructure to independent Angular modules.

Sparkle is also going to include angular modules that extend main publishing framework with visualization extensions and tools for collected data. Modules added for this purpose will be decoupled from metrics reusable throughout any supporting datasource or plugin for purposes beyond just interacting with sparkle collected info. Off the top of my head this will include charting, location and analytical dashboards capabilities.

@todo: Comb through backlog of issues and pull applicable issues into sparkle like charting.

To handle visualization effectively three main pieces are necessary.

* query graph
* filter, aggregate, and search graph (remote and client-side)
* Represent data on charts and possibly on maps

Probably need to build a workflow to facilitate loading a specific graph into a dedicated instance/db or locally via gun. This can be done to analyze small subsections of data like a single day or user over a day.

## Technologies:
* AWS Neptune | https://docs.aws.amazon.com/neptune/latest/userguide/intro.html
  * Tinkerpop | https://tinkerpop.apache.org/
  * Gremlin | https://tinkerpop.apache.org/gremlin.html
* GUNdb | https://gun.eco/ – yes the website sucks BUT its awesome technology – if you can get past the website design...
  * https://github.com/gundb/gun-flint - micro framework to create GUNdb adaptor easily
* AWS s3 | https://aws.amazon.com/s3/
* Aura / Neo4j - Free test database hosted on the cloud and gremlin compatible. Also provides visualization tools. Perfect for dev.
* Druid modules
  * lock, stock, and barrel
  * powder
  * burn
  * flash
  * bang

## Pathway

Collection of issues that have lead to the decisions contained within this document.

### Requirements
https://github.com/ng-druid/platform/issues/68

Scratchpad focused primarily on flushing out specific requirements of:

* monitoring
* logging
* tracing
* tracking

### Technology Evaluation + Graph Schema
https://github.com/ng-druid/platform/issues/121

Scratchpad focused on evaluating graph solutions and initial development of schema.

Evaluates:
* Aura
* Neptune

## Infrastructure

### Neptune + s3

**AWS Neptune** will serve as the database for logging, tracking, and monitoring metrics. Neptune requires data either be pushed to s3 or loaded from an existing data source like RDS. The path that has been chosen to load the data is to push gremlin formated csv files to s3. The reason for this decision is based on ease of development and costs. s3 provides a very cheap storage for information that is only readonly anyway. It is also easier to archive and restore data from s3. Also there is already an s3 integration part of crud that can be reused or used as a baseline for further development related to s3. The s3 crud adaptor might not be the best solution this since the current implementation is meant to push objects as json files to s3. Also the current crud interface does not implement methods to persist bulk objects up.

This is a production grade solutions that will scale well and limit costs. However, Aura db is going to be used to develop locally and proof out the concept since it is completely free.

### GUNdb + Flint

The question remains of how to actually generate the graph client-side. There are two possible solutions which are being evaluated for this. The first solution is to queue node creations and once queue reaches a certain threshold build csv file and push to s3. The other option is to  store the graph in memory using **GUN** which offers an entire framework for creating applications using a decentralized database. Research has revealed **GUN** has much to offer and provides a framework to reduce the time / complexity to build adaptors to custom storages. Therefore, it may make sense to invest time creating an integration with gun that be reused for many other purposes as well. This could be the testing ground for not only building serverless applications but decentralized, serverless applications using druid which would be pretty neat. I think it is worth exploring that route for the pure amount of value add extending the platform with de-centralized storage option.

### DEV / Local AuraDB

Use Aura DB for local dev. Fast and cheap - free.

* Aura db http end-points: https://neo4j.com/developer/javascript/
* gremlin javascript adaptor: https://github.com/apache/tinkerpop/tree/master/gremlin-javascript/src/main/javascript/gremlin-javascript

The gremlin javascript adaptor should be compatible with aura.

## Angular

### lock & stock & barrel

Global models for vertex and edge.

Vertex and edges will be distributed between these modules based on their category.

The three top level categories are:

* state mutations
* global logging and monitoring
* tracking experience metrics

### powder

Module that will provide crud adaptor for gremlin initially with http connection option for gremlin server. This method of connectivity looks to be compatible with both Aura and Neptune. However, will be limited in usage to development since connecting directly to the Aura test database is quick and cheap but is limited in scalability and production performance.

GOBble = consume | LIN = gremLIN | combined for Goblin - makes sense to me.

Alternative naming:
* bonehead - gremlins are responsible for bonehead play.

### burn

I think this is going to be needed for something to define things.

### flash

Provide flint adaptor for pushing vertex and edge gremlin csv files to s3.

Powder + Flash = Sparkle

### bang

Wire up metrix edge and vertex 

## Naming Ideas

This represents a list of ideas for creating meaningful names for all components within the metrics architecture. These are only meant to serve as ideas.

* goblin - i think to generic better options
* nut - if bolt adaptor needs to be integrated nut seems like a good name. A nut is used to hold down a bolt.
* clown - gremlins clown around. A nut is a clown and a clown is a nut.
* menace
* bad - the bad module, i like that.
* ignite - integrate with gun and flint - ignite a flint with a spark - start something - the beginning
* pow - gun goes POW
* flash - flash from barrel when gun goes off
* sparkle - bring light to dark (gremlin and gun are "dark" and "bad"). 
* trickery
* trix
* deceit
* bang
* fool

## GDPR guidelines

Investigate GDPR compliance guidelines and produce strategy to satisfy requirements.

## Vertex

### Console

* edges:
  * LOG
* to: 
  * Error
  * Info
  * Warning

### PanelPage

How to manage changes to panel page but keeping tracking info intact. I think panel page would need to have a secondary guid for a version. That way the unique guid never changes and it is easy to aggregate. I think the pane and panels also need some type of unique guid and version as well.

* properties: 
  * guid:string
* edges:
  * ENTER
  * EXIT
  * RENDER
* to:
  * PanelPage
  * Panel
  * Pane

### Pane
Represents a pane inside a panel. Panes can have various global and plugin specific interactions that convert to edges.
### Panel
Represents a pane inside a panel. Panels can have various global and plugin specific interactions that convert to edges.
### Info
### Error
### Warning
### Visitor
Represents a unique vistor. Uniqueness will be combination of ip, location info, browser, device for anonymous visits.
### Session
Represents an individual browsing session where NO HARD REFRESH has occurred. When hard refresh occurs new unique session is created.
### Store
Represents NgRx store. I would like to replicate the state of the store as a graph. Also represent physical mutations of the state as part of graph architecture.
### Action
Represents store action. This will include type and payload. The type could be a node label.
### Browser
The visitors browser.

* edge:
  * THROW
  * SCROLL
  * CLICK
  * MOUSEOVER
  * MOUSEOUT
* to:
  * ERROR
  * ELEMENT

### Element
The a low-level target for interaction. In a browser session this would be a DOMNode. This might be more complex than necessary. We also need to ask if it would be worth recreating the dom tree... now things a getting much more complex. I don't know about that. I don't think there is much value logging every bit of interaction only categorized targeted interactions with important sources like entities or content contained within an entity.

## Edge

### ENTER
Enter a page like a person enters a space/building.
### EXIT
Exit a page like a person enters a space/building.
### THROW
### VISIT
### VIEW
### FOCUS
### SCROLL
Initiate a scroll on browser or specific component / panel style like virtual list that implements scroll edge.
### DISPATCH
### RENDER
### BEGIN
### END
### WITH
### VIEW
### ENTERED
### TYPE

## Baseline / MVP

visitor BEGIN session WITH browser ENTER panelpage

VIEW might be a little misleading because it only means the content has been placed in the view. The FOCUS edge will be used to tell whether something that has been placed in the view was in focus of the browser.

Content must be rendered before it can be placed into focus.
How to handle/represent rerenders?

Things can be rendered but go unviewed. Might be hidden or outside visibility until or enacts an action user scrolls.

input 

How to implement all this in Angular is still an unknown.

* I probably want to go from gun to gremline http via way of flint-adaptor to Neo4j
* That can than be swapped out from gun to s3 to optional load to neptune.
* GUN will provide the consistent interface to be able to "easily" change the implementation.


* visitor BEGIN session
  * WITH browser
    * ENTERING panelpage[guid=a;version=1]
        * RENDERING panel[guid=a;version=3]
          * RENDERING pane[guid=a;version=1]
            * RENDERING panelpage[guid=q;version=1]
              * RENDERING panel[guid=d;version=1]
                * RENDERING pane[guid=v;version=3]
                  * RENDERED ..
                  * VIEW ..
                  * FOCUS input
                    * TYPE text[value=hello]
                  * RERENDERING pane[guid=v;version=3] - represents rerender?
                    * RERENDERED ..
                    * VIEW ..
                    * FOCUS
                * RENDERED ..
                * VIEW ..
              * RENDERED ..
              * VIEW ..
            * RENDERED ..
            * VIEW ..
          * RENDERED ..
          * VIEW ..
        * VIEW panel[guid=b;version=4]
          * VIEW pane[guid=a;version=1]
        * VIEW panel[guid=c;version=8]
          * VIEW pane[guid=a;version=1]
        * VIEW panel[guid=d;version=8]
          * VIEW pane[guid=a;version=1]
      * ENTERED ..
      * EXITING panelpage
        * EXITED ..
        * ENTER panelpage[guid=b;version=2]