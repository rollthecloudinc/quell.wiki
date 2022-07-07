1. Create Page in Editor
1. Page saved to github repo {sitename}-objects/dev directory /panelpage

# Dev

1. New Build kicked off in github repo {sitename}/dev
1. Build Includes new page as page panelpages2.ts file.
1. Build generators routes file including new page url(s) - configurable pre-renderable routes...
1. Build kicks of pre-render
1. Build is uploaded to {sitename}-build/dev
1. Azure site is replaced with new build under {sitename}-build/dev 

# Prod

1. Promote new page to prod (mr {sitename}-objects/dev -> {sitename}-objects/master with only new page changes
1. New Build kicked off in github repo {sitename}/master
1. Build Includes new page as page panelpages2.ts file.
1. Build generators routes file including new page url(s) - configurable pre-renderable routes...
1. Build kicks of pre-render
1. Build is uploaded to {sitename}-build/master
1. Azure site is replaced with new build under {sitename}-build/master
