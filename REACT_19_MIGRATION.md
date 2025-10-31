# React 19 Migration Guide

Craft.js is now fully compatible with React 19! This guide helps you understand the changes and how to migrate your existing code.

## What Changed in React 19

React 19 deprecated `React.forwardRef` in favor of directly passing `ref` as a prop to functional components. This simplifies component authoring and removes the need for wrapper functions.

## Changes Made to Craft.js

We've updated the library to be React 19 compatible while maintaining backwards compatibility:

### 1. Experimental Slate Package
- Updated `experimental/slate/src/extend/editable/Editable.tsx` to use the new ref prop pattern
- Removed `React.forwardRef` wrapper in favor of direct ref prop

### 2. Examples  
- Updated `examples/basic/src/Link.js` to demonstrate React 19 compatible patterns
- Maintained backwards compatibility for existing React versions

### 3. Documentation
- Updated API documentation to show both React 19 and legacy patterns
- Added migration examples in the useNode documentation

## Migrating Your Components

### Before (React 18 and earlier)
```jsx
const MyComponent = React.forwardRef((props, ref) => {
  const { connectors } = useNode();
  return (
    <div ref={ref}>
      {props.children}
    </div>
  );
});
```

### After (React 19+, recommended)
```jsx
const MyComponent = ({ ref, ...props }) => {
  const { connectors } = useNode();
  return (
    <div ref={ref}>
      {props.children}
    </div>
  );
};
```

### Legacy Support
If you need to support both React 18 and React 19, you can still use `React.forwardRef`:

```jsx
const MyComponent = React.forwardRef((props, ref) => {
  const { connectors } = useNode();
  return (
    <div ref={ref}>
      {props.children}
    </div>
  );
});
```

## Connector Usage Patterns

The way you use Craft.js connectors remains the same:

```jsx
// This works the same in both React 18 and 19
const UserComponent = ({ ref }) => {
  const { connectors: { connect, drag } } = useNode();
  
  return (
    <div ref={ref => connect(drag(ref))}>
      Your component content
    </div>
  );
};
```

## Peer Dependencies

All Craft.js packages now support React 19:
- `@craftjs/core`: `^16.8.0 || ^17 || ^18 || ^19`
- `@craftjs/layers`: `^16.8.0 || ^17 || ^18 || ^19`
- `@craftjs/utils`: `^16.8.0 || ^17 || ^18 || ^19`

## Breaking Changes

There are **no breaking changes** for existing applications. All existing React 18 code will continue to work with React 19.

## Benefits of React 19

1. **Simpler component definitions** - No need for `forwardRef` wrapper
2. **Better TypeScript support** - Direct ref typing without wrapper complexity
3. **Improved performance** - Less function call overhead
4. **Cleaner code** - More straightforward component authoring

## Need Help?

If you encounter any issues during migration:
1. Check that your peer dependencies support React 19
2. Ensure your TypeScript types are up to date (`@types/react@^19.0.0`)
3. Review our updated examples in the repository
4. Open an issue on GitHub if you find compatibility problems