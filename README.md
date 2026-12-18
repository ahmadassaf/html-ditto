# html-ditto → `json-ditto/html`

**html-ditto is no longer maintained.** Its HTML engine now ships inside [json-ditto 2.0](https://github.com/ahmadassaf/json-ditto) as `json-ditto/html`, built on the same mapping engine as JSON input.

```sh
npm uninstall html-ditto
npm install json-ditto cheerio
```

```javascript
// Before
const Ditto = require('html-ditto');
// After
const Ditto = require('json-ditto/html');

const result = await new Ditto(mappings, plugins).unify(html);
```

The mapping syntax is the same: CSS selectors with `^^text`, `^^html`, `^^value`, `^^attr(name)` and `^^data(name)`, a trailing `*` to iterate children, `%%BOOLEAN`, and the `$output` / `$innerDocument` / `$mappings` / `$key` / `$required` / `$push` directives. html-ditto's test suite is part of json-ditto's suite; only the expected values for fallbacks inside plugin arguments changed (see below).

## What changes when you move

- **Mappings cannot run code.** html-ditto passed `>>%…`, `$…` and `@!…` to `eval`. In json-ditto `>>%` is parsed as JSON, and `@!` throws unless you pass `{ allowEval: true }`.
- **Empty elements keep their field.** Both versions leave out a field whose selector matches nothing. html-ditto also dropped a field when the element existed but its text was empty; `json-ditto/html` returns `''` for it. Use `selector||>>default` or `$required` if you relied on the old behaviour.
- **Fallbacks inside plugin arguments work.** `@concatName(a|b||>>x|c)` now uses `x` only when `b` is missing.
- **Plugin arguments keep their positions.** html-ditto dropped falsy arguments, which shifted the remaining ones.
- **The document is parsed once** per `unify()` call instead of once per selector.
- **Plugins stay on their instance.** html-ditto added custom plugins to the shared `ditto-plugins` defaults.
- New: `%%NUMBER`, TypeScript declarations and custom resolvers.

See the [json-ditto README](https://github.com/ahmadassaf/json-ditto#html-input) and [changelog](https://github.com/ahmadassaf/json-ditto/blob/main/CHANGELOG.md) for details.

The 1.0.2 source stays in this repository for reference.
