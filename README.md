# `@brett_lamy/mobile-components`

Reusable React primitives for native-feeling mobile navigation:

- A configurable fixed tab bar
- A header that hides while scrolling down and returns while scrolling up
- Article-aware alphabetized lists with sticky section headers
- A draggable A-Z index with nearest-populated-section fallback
- Optional portal rendering for fixed controls inside transformed layouts

## Install

```bash
npm install @brett_lamy/mobile-components
```

Import the shared structural styles once in your application:

```tsx
import '@brett_lamy/mobile-components/styles.css';
```

## Example

```tsx
import {
  AlphabetizedList,
  CollapsingHeader,
  MobileTabBar,
  alphabetize,
  useScrollChrome,
} from '@brett_lamy/mobile-components';

const groups = alphabetize(people, (person) => person.name);
const chrome = useScrollChrome();

<CollapsingHeader
  hidden={chrome.hidden}
  scrolled={chrome.scrolled}
  scrollRootRef={pageRef}
>
  <h1>People</h1>
</CollapsingHeader>

<AlphabetizedList
  groups={groups}
  renderItem={(person) => <button key={person.id}>{person.name}</button>}
  headingClassName="people-heading"
  indexPortal={document.body}
/>

<MobileTabBar
  active={tab}
  items={tabs}
  onChange={setTab}
  hidden={chrome.hidden}
/>
```

The components expose stable class names and accept app-specific class names,
so visual tokens remain owned by the consuming product.

## Development

```bash
npm install
npm run typecheck
npm run build
npm pack --dry-run
```

## License

MIT
