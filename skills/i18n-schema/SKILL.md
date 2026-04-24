---
name: i18n-schema
description: >
  Generate and validate i18n translation constraint schema files (schema.ts).
  Use when adding or updating translation keys, creating new locale files,
  reviewing translation quality, or auditing i18n key coverage. Triggers include
  adding translation keys, creating new locales, translating UI, working with
  i18n schema, translation constraints, validating translations, or any task
  involving i18n key management and translation quality assurance.
---

# i18n Schema

Generate and validate translation constraint schema for i18n keys.

## Constraint Types

Every i18n key has a constraint type that tells translators (human or AI) what scale to use:

| Type         | Rule                                                                                                | Risk it prevents                                                          |
| ------------ | --------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| **slot**     | Space-fixed UI element (button, label, badge, title). Maximize brevity.                             | Translation too long → overflow                                           |
| **flow**     | Space-elastic text (hint, description, error message). Prioritize natural phrasing.                 | Translation stiff / translationese                                        |
| **entity**   | Technical term, product name, protocol name. Don't translate, or follow target-language convention. | Over-translation (e.g. "Base URL" translated as if it were a common noun) |
| **template** | Contains `{variable}` placeholders. Variables immutable, word order adjustable.                     | Word order errors, variable meaning lost                                  |

## Schema File Format

Create `schema.ts` alongside locale files (`en.ts`, `zh-CN.ts`, etc.):

```ts
// i18n/schema.ts
type ConstraintType =
  | 'slot'
  | 'flow'
  | 'entity'
  | 'template'
  | `template:${string}`

const schema = {
  // slot — space-fixed, brevity first
  'common.apply': 'slot',
  'toolApprovalsDialog.useAuto': 'slot',

  // flow — space-elastic, natural phrasing first
  'exitAppDialog.warning': 'flow',
  'approvalDialog.awaitingUserAction': 'flow',

  // entity — don't translate, or follow convention
  'configDialog.baseUrlTitle': 'entity',
  'configDialog.apiKeyTitle': 'entity',
  'mcpSettingsDialog.title': 'entity',

  // template — variables immutable; describe vars after colon when meaning is non-obvious
  'mcpSettingsDialog.serverCount': 'template:count=number of MCP servers',
  'chatPage.headerStats': 'template:messages=message count,tokens=token count',
  'toolApprovalsDialog.currentPrefix':
    'template:mode=approval mode(auto/normal/strict)',
  'mcpSettingsDialog.reloadFailed': 'template', // {error} is self-explanatory
} satisfies Record<string, ConstraintType>

export default schema
export type { ConstraintType }
```

### Format rules

- Plain type: `'slot'`, `'flow'`, `'entity'`, `'template'`
- Template with variable descriptions: `'template:var=meaning,var2=meaning2'`
- Only add variable descriptions when meaning is non-obvious from context
- Variable descriptions use the project's source language

## Inferring Types from Key Names

Most keys can be auto-inferred — only annotate when inference is ambiguous:

| Key pattern                                          | Inferred type      |
| ---------------------------------------------------- | ------------------ |
| `*Title`, `*Label`                                   | slot               |
| `*Button`, `*Action`                                 | slot               |
| `*Hint`, `*Detail`, `*Description`                   | flow               |
| `*Message`, `*Warning`, `*Instruction`               | flow               |
| `*Placeholder`                                       | depends on content |
| Contains `{variable}`                                | template           |
| `*Prefix`, `*Suffix` (concatenation fragments)       | template           |
| Tech terms visible in value (API Key, Base URL, MCP) | entity             |

## When to Annotate Explicitly

**Must annotate:**

- Template keys where variable meaning is non-obvious (e.g. `{count}` = what?)
- Concatenation fragments that are assembled at runtime
- Keys in `common` namespace reused across contexts
- Keys where naming pattern misleads (e.g. `interleavedThinkingTitle` contains both slot title AND flow instruction)

**Skip annotation:**

- Keys where type is obvious from naming pattern
- Entity keys where the English value makes it self-evident (e.g. value is "MCP", "OpenAI")

## Workflow

### 1. Generate schema for new keys

When new translation keys are added to `en.ts`:

1. Read `en.ts` to find new keys not yet in `schema.ts`
2. For each new key, determine constraint type:
   - Check naming pattern against inference table above
   - Read the English value for content clues
   - If template, list all `{variables}` and assess if meaning is obvious
3. Add entries to `schema.ts`
4. Priority: template keys first (highest error risk), then entity, then slot/flow

### 2. Validate schema coverage

Build and run a validation script (see "Build a Validation Script" section). The script checks:

- Every key in schema exists in source locale
- Every template key has variables matching source locale
- Coverage report: percentage of source locale keys annotated in schema
- Missing variable descriptions for template keys

### 3. Apply constraints in translation

When translating to a new locale:

1. Feed schema + en.ts to translator (human or AI)
2. Use constraint rules as translation instructions
3. Per-type rules:
   - **slot**: Count characters. If target language tends longer (DE, FR), use abbreviations
   - **flow**: Read aloud. If it sounds like translationese, rewrite
   - **entity**: Check industry convention for that term in target language
   - **template**: Verify each `{variable}` appears in output. Check assembled result reads naturally

### 4. Audit existing translations

To review quality of existing locale files:

1. Read schema + en.ts + target locale
2. For each annotated key, check if translation follows constraint
3. Flag violations:
   - slot translated too long
   - entity over-translated
   - template with missing or reordered variables
   - flow that reads like word-for-word translation

## Build a Validation Script

The validation script is project-specific — it must parse the project's locale file format and variable syntax. Build one adapted to the target project.

### Required checks

Every validation script must implement these checks:

1. **Schema key existence** — every key in schema must exist in source locale
2. **Constraint type validity** — only `slot`, `flow`, `entity`, `template`, `template:*` allowed
3. **Template variable alignment** — variables described in schema must match `{vars}` in source locale value
4. **Coverage report** — how many source locale keys are annotated vs total
5. **Uncovered template keys** — list template keys missing from schema (highest priority to annotate)

### Adapt to project format

Before writing the script, identify:

| Project characteristic | What to detect                                  | Affects                   |
| ---------------------- | ----------------------------------------------- | ------------------------- |
| Locale file format     | `.ts` / `.json` / `.yaml` / `.po`               | Parser logic              |
| Object structure       | Nested keys (`a.b.c`) vs flat keys (`a_b_c`)    | Key path resolution       |
| Variable syntax        | `{var}` / `${var}` / `%s` / `{{var}}` / `<var>` | Variable extraction regex |
| Source locale file     | `en.ts` / `en.json` / `messages.pot`            | File path in script       |
| Schema file location   | Alongside locales, or separate dir              | File path in script       |

### Example: Nested objects with `{variable}`

```
extract_variables(text):
    find all matches of pattern "{word}" in text
    return list of captured words

parse_nested_to_dot_paths(object):
    recursively walk object, building "parent.child.key" paths
    return flat map of dot-path → value
```

### Example: Flat JSON with `{{variable}}`

```
extract_variables(text):
    find all matches of pattern "{{word}}" in text
    return list of captured words

parse_locale(path):
    read and parse JSON file
    keys are already flat strings
```

### Example: gettext PO files

```
extract_variables(text):
    find all matches of pattern "%(name)s"  // named placeholders
    // or find all "%s" / "%d"               // positional placeholders
    return list of captured names
```

### What to generate

Produce a validation script in whatever language fits the project's toolchain that:

1. Takes schema file path and source locale file path as arguments
2. Parses both files using format-appropriate logic
3. Runs all 5 required checks
4. Exits 0 on pass, 1 on errors (warnings are non-fatal)
5. Prints actionable output — not just "fail" but which key failed and why
