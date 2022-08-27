## Summary

Sheath arms designers and content creators with the ability to style panel pages directly inside browser dev tools and retain those changes when the page is reloaded.

## Explaination

Explaination of sheath reduction algorithm and ways to improve accuracy.

```typescript
const path = domElementPath.default(record.target);
let rebuiltSelector = '';
```

Given a [Mutation Record](https://developer.mozilla.org/en-US/docs/Web/API/MutationRecord) target [domElementPath](https://www.npmjs.com/package/dom-element-path) is used to generate a CSS selector.

```typescript
const pieces = path.split(' ');
const optimizedSelector = pieces.reduce((p, c, i) => c.indexOf('.pane-') !== -1 || c.indexOf('.panel-') !== -1 ? { selector: [ ...p.selector, c.replace(/^(.*?)(\.pane-|\.panel-page|\.panel-)([0-9]*)(.*?)$/,'$2$3') ], chars: p.chars + c.length, lastIndex: p.chars + i + c.length } : { ...p, chars: p.chars + c.length }, { selector: [], chars: 0, lastIndex: 0 });
```

The path is than converted to an array for each part of the selector separated by a space. An **optimized selector** is generated using only elements that identify as a panel, pane, or nested panel page. All other elements in the path are thrown away.

```typescript
if (optimizedSelector.selector.length !== 0) {
  // console.log('after selector', k.slice(optimizedSelector.lastIndex))
  rebuiltSelector = ( optimizedSelector.selector.join(' ') + ' ' + path.slice(optimizedSelector.lastIndex).split('>').join('')).replace(/(\.ng\-[a-zA-Z0-9_-]*)/gm,'');
  if (rebuiltSelector.indexOf('.panel-page') === 0) {
    rebuiltSelector = rebuiltSelector.substr(12).trim();
  }
}
```