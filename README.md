<h1 align="center">DataCamp Light</h1>
<p align="center">
  Convert any website or blog into an interactive learning platform for data science.
</p>

[![DataCamp Light banner](./banner.png "Banner")](https://cdn.datacamp.com/dcl/v4/prod/index.html)

DataCamp Light is an embeddable widget that turns plain HTML code blocks into runnable,
checkable exercises: learners edit code in the page itself, the widget runs it, and the
submission is graded against the exercise's Submission Correctness Test (SCT). Python,
R, shell and SQL are supported.

- [Examples](https://cdn.datacamp.com/dcl/v4/prod/index.html)
- [Configurator](https://cdn.datacamp.com/dcl/v4/prod/example.html)

## How to use

Include the script bundle on your page — it registers its fonts and injects its styles
itself, so no separate `<link>` is required:

```html
<script
  type="text/javascript"
  src="https://cdn.datacamp.com/dcl/v4/prod/dcl-react.js"
></script>
```

`https://cdn.datacamp.com/dcl/v4/prod/` always points at the newest release.

The library auto-boots every `[data-datacamp-exercise]` element once the DOM is ready.

If your app adds exercises dynamically after the initial page load (for example, in a
single-page application), call:

```js
window.dcl.init();
```

### Public API

The bundle installs a `window.dcl` object when it evaluates:

- `window.dcl.init()` — scans `[data-datacamp-exercise]` and boots each element
- `window.dcl.bootElement(element)` — boots one element (the path to use when you add an embed after page load)
- `window.dcl.getSettings(element)` — synchronously parses an element into `ExerciseSettings` (element attributes, code blocks, `data-settings`)
- `window.dcl.createWasmSession(language)` — creates a headless session exposing `initialize(params)`, `runCode(params)`, `submitCode(params)` and `destroy()` (plus `runCommand(params)` for shell). Normal embeds never need it

## Writing the HTML block

Place HTML blocks in the format below anywhere on your page:

<!-- prettier-ignore -->
```html
<div
  data-datacamp-exercise
  data-lang="python"
  data-packages=""
  data-height="auto"
>
  <code data-type="pre-exercise-code">
    # This will get executed each time the exercise gets initialized
    b = 6
  </code>
  <code data-type="sample-code">
    # Create a variable a, equal to 5
    # Print out a
  </code>
  <code data-type="solution">
    # Create a variable a, equal to 5
    a = 5
    # Print out a
    print(a)
  </code>
  <code data-type="sct">
    Ex().check_object("a").has_equal_value()
    Ex().success_msg("Great job!")
  </code>
  <div data-type="hint">
    Use the assignment operator (<code>=</code>) to create the variable
    <code>a</code>.
  </div>
</div>
```

### HTML Data Attributes

All configuration options are passed as data attributes on the root exercise element
(the attribute name is the camelCase setting in kebab-case, e.g. `showRunButton` →
`data-show-run-button`):

| Attribute                   | Type             | Default               | Description                                                                                                                                                                                                                                                                                                                            |
| :-------------------------- | :--------------- | :-------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `data-datacamp-exercise`    | Flag             | —                     | Identifies the `<div>` as an interactive DataCamp Light exercise.                                                                                                                                                                                                                                                                      |
| `data-lang`                 | String           | `r`                   | Target language: `python`, `r`, `shell` or `sql`. Any other language (`txt`, `json`, `javascript`, …) enters **Editor-Only Mode**: an editable editor with no code execution.                                                                                                                                                            |
| `data-packages`             | String           | `""`                  | Comma-separated packages to install at runtime: Python from PyPI (e.g. `pandas==1.5.3, numpy`), R from a CRAN repository (e.g. `dplyr`).                                                                                                                                                                                                |
| `data-height`               | Number / String  | `auto`                | Height mode. A number sets a fixed height in `px`. `auto` (or omitted) sizes the editor to the initial sample code (`240px` minimum) and the shell terminal to the whole widget (`300px` minimum). `grow` makes the editor (`python`, `r`, `sql`) follow its content while typing (minimum `240px`, capped at `800px` with internal scrolling); dragging the resize handle pins a fixed height and Reset unpins it. |
| `data-theme`                | String           | `undefined`           | Initial theme: `light` or `dark`. When omitted, the widget inherits the user's operating-system colour scheme (`prefers-color-scheme`).                                                                                                                                                                                                 |
| `data-autocomplete`         | Boolean          | `true`                | Set to `false` to disable editor autocompletion.                                                                                                                                                                                                                                                                                       |
| `data-show-ai`              | Boolean          | `true`                | Set to `false` to disable the AI features ("Explain Code" and "Fix & Explain").                                                                                                                                                                                                                                                         |
| `data-show-run-button`      | Boolean          | `false`               | Shows the "Run Code" button next to "Submit Answer" on a graded exercise. Run is always shown when the exercise has no SCT (there is no Submit to fall back on), so omitting this attribute never leaves the widget without an action.                                                                                                     |
| `data-allow-solution-error` | Flag             | `false`               | Tolerates a solution that raises while grading instead of failing the submission.                                                                                                                                                                                                                                                       |
| `data-shared-environment`   | String / Boolean | `undefined`           | Shares one runtime environment and one virtual filesystem with every other widget carrying the same value (`true` is itself a group name). Pre-exercise code, solution and SCT stay per exercise; SQL can share an environment with Python and shell.                                                                                    |
| `data-no-lazy-load`         | Flag             | `false`               | When present, boots the exercise immediately instead of waiting for it to reach the viewport.                                                                                                                                                                                                                                           |
| `data-impact-tracking-link` | String           | `undefined`           | Affiliate tracking path appended to the "Powered by DataLab" link; an absolute URL is used as-is, otherwise it is prefixed with `https://datacamp.pxf.io`.                                                                                                                                                                              |
| `data-utm-source`           | String           | `datacamp_light`      | Custom UTM source parameter passed to the "Powered by DataLab" link.                                                                                                                                                                                                                                                                    |
| `data-utm-campaign`         | String           | `powered_by_datalab`  | Custom UTM campaign parameter passed to the "Powered by DataLab" link.                                                                                                                                                                                                                                                                   |
| `data-settings`             | String           | `undefined`           | Encoded form: the settings, SCT, setup code and hint are a base64-encoded, URI-encoded JSON string in the attribute, while the solution stays in a nested `<code data-type="solution">` block so crawlers can read it. Content keys in the JSON override the nested blocks.                                                 |

`data-settings` is read through the same field table as the attributes, so a key in the
JSON behaves exactly like its `data-*` counterpart.

### Pre-Exercise Code

Pre-exercise code executes in the background when the exercise environment initializes. Use it to preload datasets or setup variables:

<!-- prettier-ignore -->
```html
<code data-type="pre-exercise-code">
  # Preload variables or datasets
  pi = 3.14159
</code>
```

### Sample Code

Initial starter code rendered inside the editor:

<!-- prettier-ignore -->
```html
<code data-type="sample-code">
  # Calculate circle area with radius 5
  radius = 5
  area =
  print(area)
</code>
```

### Solution

Target solution code checked during evaluation or shown when the learner clicks "Show Solution":

<!-- prettier-ignore -->
```html
<code data-type="solution">
  radius = 5
  area = pi * (radius ** 2)
  print(area)
</code>
```

### Submission Correctness Test (SCT)

Evaluates the learner's submitted code against the solution:

- **Python**: [pythonwhat](https://github.com/datacamp/pythonwhat) / [protowhat](https://github.com/datacamp/protowhat) (e.g. `Ex().check_object('area').has_equal_value()`)
- **R**: [testwhat](https://github.com/datacamp/testwhat) (e.g. `ex() %>% check_object('area') %>% check_equal()`)
- **Shell**: [shellwhat](https://github.com/datacamp/shellwhat)
- **SQL**: [sqlwhat](https://github.com/datacamp/sqlwhat)

<!-- prettier-ignore -->
```html
<code data-type="sct">
  Ex().check_object("area").has_equal_value()
  Ex().success_msg("Great job calculating the area!")
</code>
```

### Hint

HTML or Markdown hint text displayed when the learner clicks "Show Hint":

<!-- prettier-ignore -->
```html
<div data-type="hint">
  Use the exponent operator (<code>**</code>) to square the radius:
  <code>radius ** 2</code>.
</div>
```

### Theme Switching

The widget auto-inherits the operating system's dark or light appearance; setting
`data-theme="light"` or `data-theme="dark"` enforces an initial theme, and learners can
toggle at any time from the footer.

### AI Features

With `data-show-ai` left at its default, the action bar offers "Explain Code", and code
that raises while running gets "Fix & Explain" — an explanation plus a diff you can
accept or reject.

### Loading Style

To hide the raw exercise code until the widget is ready, add this CSS to your page:

```css
[data-datacamp-exercise],
.datacamp-exercise:not(.datacamp-exercise-initialized) {
  visibility: hidden;
}
```

### Content Security Policy

An embedding site's Content Security Policy has to allow the directives below, or the
widget cannot start:

```text
script-src  'self' 'wasm-unsafe-eval' https://cdn.datacamp.com https://cdn.jsdelivr.net
worker-src  'self' blob:
connect-src 'self' https://cdn.datacamp.com https://cdn.jsdelivr.net https://pypi.org https://files.pythonhosted.org https://assets.datacamp.com https://ai-api.datacamp.com https://www.datacamp.com
style-src   'self' 'unsafe-inline'
font-src    'self' data: https://cdn.datacamp.com
img-src     'self' data: blob:
```

## This repository

`master` holds no source code. The current version (v4) is not published in this
repository. The source of earlier versions lives on their own branches:

- [`v2`](https://github.com/datacamp/datacamp-light/tree/v2) — 2.x
- [`v3`](https://github.com/datacamp/datacamp-light/tree/v3) — 3.x

The source on each version branch can be published under the licence declared in that
branch's `LICENSE` files.
