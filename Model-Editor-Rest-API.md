Overview of configuration schema for graphical model-editor.

## /rest/v1/modles/:modelId/inspector

- __Old url:__ /model_specific/:modelId/inspector.js
- __Generator:__ de.htwg.zeta.server.generator.generators.shape.GeneratorInspectorDefinition
- __Comment:__
  - JSON is without the static `zeta.MLink` shape
  - Entry `groups` beside `inputs` is not part of the JSON
  - function calls like `_.extend(...)` and `inp(...)` are not part of the JSON

```json
{
  "<shape-name>": {
    "inputs": {
      "attr": {
        "<shape-class>": {
          "<attribute>": { "<options>..." }
        }
      }
    }
  },
  "<shape-name>..."
}
```
