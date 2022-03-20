Spearhead is a slimmed down version of druid. In spearhead only required plugin managers will exist with small exception of required plugins like for basic layouts. Everything else will be factored out into separate, independent angular extensions that can be loaded either by a package manager as a lib or via module federation as a independent app. The primary goal of spearhead is to optimize druid for micro front-end and extension orchestration. To achieve this each module in druid will be scrutinized as to whether it can be omitted from core skeleton or needs some refactoring to move things out of it.

# Audit

## utils
## auth
## oidc
## plugin
## material
## attributes
## content
## alias
## token
## snippet
## bridge
## dparam
## durl
## datasource
## context
## rules
## refinery
## crud
## tractorbeam
## alienalias
## keyval
## awcog
## aws3
## awos
## deity
## style
## transform
## outsider
## panels
## layout
## state
## loop
## rest
## render
## media
## pages
## pagealias
## formly
## forms

# Extensions

## AWS

All aws modules can be moved to extension.

* awcog
* awos
* aws3

## Forms

Forms module can be moved to extension.

## Formly

Although deprecated formly module can be moved into extension.

## Pages::ContentTypes

All content types defined inside pages module can be extracted into independent extension like base-plugins or something.

Although deprecated formly module can be moved to extension.

## Media

Media can be independent extension to manage media. Although this kind of falls under forms as well because eventually forms will support different media capabilities like uploading images, videos, audio, etc.

## Rest

Error on the side of caution with rest since it is so useful. However, it could be part of an extension instead.