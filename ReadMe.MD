module/rate - V8 module

The rate module is a tiny example module that shows how to structure and export functions in this V8 runtime. It is intentionally small and meant as a starting point.

Learn more at https://instago.ai.

## Technical reference

### Exports

- `example(args)`

### Usage

```js
const rate = require('rate@latest');

const result = rate.example({ hello: 'world' });
```

### Configuration

No environment keys are required or optional. See `modules_cache/@instago/rate/latest/env.json`.

### Examples

```js
const rate = require('rate@latest');

const res = rate.example({ action: 'ping' });
if (res && res.ok) {
  console.log('rate.example ok:', res.args);
}
```
