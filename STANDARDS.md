# Apache Hop Production Standards

## 1. Directory Structure and Organization

- Keep workflows and pipelines logically separated by subject area (e.g., `auth/`, `users/`, `accounts/`, `products/`).
- Use a central wrapper workflow (e.g., `00_frs_wrapper.hwf`) in `00_main/` as the single entry point.
- Keep reusable metadata definitions (database connections, run configurations) in a central `metadata/` directory.

## 2. Parameterization and Variables

- NEVER hardcode paths. Always use relative locations referencing the environment variable `${PROJECT_HOME}`:
  `filename: ${PROJECT_HOME}/hop_logic/accounts/frs_accounts_merge.hpl`
- Declare inputs and run-time parameters under `<parameters>` in workflows and pipelines.
- Pass parameters explicitly to child sub-pipelines and sub-workflows.

## 3. Pipeline Design Standards

- **Avoid Large SQL in Table Inputs:** Do not write complex or monolithic SQL statements with joins inside a `Table Input` transform.
- **Avoid SQL Aliasing (AS):** Do not use `SELECT original_column AS renamed_column` inside `Table Input` SQL queries to map names for downstream operations. Keep SQL select lists matching the source database schema exactly.
- **Prefer Stream Lookups:** Instead of SQL joins, use separate `Table Input` transforms for each table and join streams using a `Stream Lookup` (or `Merge Join`) transform. This improves maintainability and leverages Hop's pipeline stream capabilities.
- **Use Stream Lookup Native Renaming:** When bringing in data for a join, select the raw columns in the `Table Input` and use the built-in `<rename>` tag inside the `<value>` block of the downstream `Stream Lookup` transform.
  - _Correct (Stream Lookup Rename):_
    - Table Input SQL: `SELECT code, description FROM wh_products`
    - Stream Lookup Config: Look up `code`, rename to `internal_product_code`.
  - _Incorrect (SQL Alias):_
    - Table Input SQL: `SELECT code AS internal_product_code FROM wh_products`
- **Use Select Values for Other Renaming:** If renaming is needed outside of a lookup, always use a native `Select Values` transform immediately following the input step.
- **Clean Up Stream Before Output:** The end of the pipeline stream should match the target output structure. Instead of mapping many fields inside output transforms (Table Output, File Output, etc.), place a `Select Values` transform immediately before the output step. Use this step to select, rename, and clean up fields so the target output step can use automatic field mapping.
- **Routing & Conditional Transforms (Mandatory Targets):** When implementing conditional or routing transforms (such as `FilterRows`, `JavaFilter`, or `SwitchCase`), you **must always** explicitly define the destination tags (e.g., `<send_true_to>`, `<send_false_to>`, or `<target>`) inside the `<transform>` block. Never omit these tags or rely on engine default routing behavior, even if there is only a single downstream hop connected, as this causes production failures.
- **Multiple Downstream Destinations (Copy vs Distribute):** When a transform connects to multiple downstream steps, you must explicitly set the `<distribute>` tag based on routing logic.
  - Set `<distribute>N</distribute>` to **Copy** (clone every row and send a complete copy of the stream to all target transforms, e.g., parallel processing or audit logging).
  - Set `<distribute>Y</distribute>` to **Distribute** (split/load-balance rows round-robin across target transforms).
  - Never omit or leave this as default if Copying is intended, as Apache Hop defaults to Distribute, which will starve downstream branches of required rows.

## 4. Logging & Error Collection

- Log incoming parameters at the start of any workflow using a `WRITE_TO_LOG` action.
- Ensure failure actions point to an email notifying on failures or collector files like `failures_collector.hpl`.

## 5. XML Cleanliness

- Ensure `<name_sync_with_filename>` is set to `Y` on all workflows and pipelines.
- Always use standard UTF-8 XML header: `<?xml version="1.0" encoding="UTF-8"?>`.
- **XML Type Resolution**: Never guess XML `<type>` tags from manual filenames in `hop-user-manual/`. For example, `getsystemdata.adoc` implements `<type>SystemInfo</type>`. Always verify exact XML names and structures by searching the `hop-transform-documentation/` test cases or using `TRANSFORMS_*.md` category guides.

## 6. XML Documentation & Notepad Standards

Every pipeline (`.hpl`) and workflow (`.hwf`) must contain a `<notepads>` block at the top containing three standard, color-coded header notes. All header notes must use `<fontname>Noto Sans</fontname>` with `<fontsize>10</fontsize>`.

> **CRITICAL:** While you CAN set the `<width>` element, Apache Hop does not auto-wrap text inside notepads. If any line of text is longer than the configured width, Hop automatically stretches the notepad box horizontally to fit the text. To maintain the narrow layout and prevent overlapping, **you must use manual line breaks (newlines) in the `<note>` text**, keeping lines under ~35-40 characters.

### 6.1 Mandatory Notepad Blocks

#### A. User Story Block (`#Story`)

- **Color:** Light Blue / Sky Blue (Red: 201, Green: 232, Blue: 251)
- **GUI Position:** `xloc=0`, `yloc=0`, `width=224`, `height=96` (fully snapped to 32px grid)
- **Content Guidelines:**
  - **Contextual Purpose:** Describe actual logic or business flow of this specific pipeline/workflow.
  - **Strictly Concise:** Keep it brief (maximum 3-4 lines of text).
  - **No Placeholders:** Ban generic copy-pasted text (e.g., _"Truncates and loads the target table"_). Every file must have a unique, contextual description.
  - **Line Breaks:** Keep lines under 40 characters so text fits cleanly on the canvas without stretching the notepad box.
- **Standardized Template:**

```text
#Story
[Concise contextual description
of what this pipeline/workflow
actually does]
```

- **Compliant Example:**

```text
#Story
Extracts daily orders,
filters out test accounts,
and prepares billing staging.
```

#### B. Testing Instructions Block (`#HowToTest`)

- **Color:** Green (Red: 138, Green: 226, Blue: 52)
- **GUI Position:** `xloc=256`, `yloc=0`, `width=352`, `height=96` (fully snapped to 32px grid)
- **Content:** How to safely execute/test the pipeline, idempotency details, stored procedure dependencies.
- **Example (with explicit line breaks):**

```text
#HowToTest
Idempotent, just Run!
```

#### C. Author & Metadata Block (`#Author`)

- **Color:** Light Blue / Sky Blue (Red: 201, Green: 232, Blue: 251)
- **GUI Position:** `xloc=640`, `yloc=0`, `width=448`, `height=96` (fully snapped to 32px grid)
- **Content:** Author list, creation/modification date, and copyright statement.
- **AI Authorship Policy:** Whenever an AI agent creates or edits the file, the `#Author` block **must** include AI attribution to maintain origin trace. Use the specific AI agent/tool name when known (for example, `<Agent Name> (AI Agent)`). If the specific tool name is unknown or project policy requires generic attribution, use `AI Agent`.
- **Example (with explicit line breaks):**

```text
#Author: <Primary Author>
& <Agent Name> (AI Agent)
#Date: <YYYY-MM-DD>
#Copyright: <Company Name>
```

### 6.2 Optional Notepad Blocks

#### D. Variable Block (`#Variables`)

- **Color:** Yellow/Beige (Red: 201, Green: 232, Blue: 251)
- **GUI Position:** Placed clearly next to header blocks.
- **Content:** List of parameters and runtime context variables required.
- **Example (with explicit line breaks):**

```text
#Variables
- RUN_DATE: YYYY-MM-DD
- BATCH_ID: Numeric ID
```

## 7. Transform Placement and 2D Layout Standards

- **Viewport-First Design**: Keep all workflows and pipelines visible inside a standard screen viewport. Minimize scrolling where possible.
- **Allowed 2D Flows**:
  - **S-Curve Flow**: Left-to-Right stream -> Drop Down (yloc + 128px or + 160px) -> Right-to-Left stream.
  - **U-Curve Flow**: Left-to-Right stream -> Drop Down (yloc + 128px or + 160px) -> Left-to-Right stream.
- **Strict Grid Alignment**: Always enable and snap to grid using standard **32px** steps.
- **Spacing Guidelines**:
  - **Horizontal spacing**: 192px (6 grid units) or 224px (7 grid units) minimum distance between connected transform centers to guarantee that up to 20-character names never overlap.
  - **Vertical row spacing**: Exactly 128px (4 grid units) or 160px (5 grid units) vertical gap between rows to maintain perfect alignment.
- **No Crossing Paths**: Avoid diagonal hops or intersecting paths. If branching, branch cleanly up or down by 128px or 160px first, then run parallel streams.
- **No Nodes on Unrelated Hops**: Never place transforms or actions on top of hops not connected to them. This makes unrelated steps look connected and is highly confusing. Keep hops clear of unrelated nodes.

## 8. Nesting, Limits, and Developer Guardrails

- **File Complexity Limits**:
  - **Pipelines**: Maximum 20 transforms per `.hpl` file.
  - **Workflows**: Maximum 15 action nodes per `.hwf` file.
- **Nesting Depth**: Aim for a maximum of 3 levels (Master Wrapper -> Subject Workflow -> Leaf Pipeline). Allow 4 levels only for massive, multi-phase systems. Never go 5 or deeper.
- **Transform & Action Naming (Strict Brevity)**:
  - **Ban Type Prefixes**: Do NOT prefix names with their types (e.g. `Table Output - Dim Customers` or `Select Values - Prep t060` are anti-patterns. The GUI icons already identify types).
  - **Strict Character Cap**: All transform and action labels must be a maximum of **20 characters**.
  - **Ban File Extensions**: Action names in workflows representing sub-pipelines or sub-workflows must omit the `.hpl` and `.hwf` extensions (e.g., use `Load Customers` instead of `load_customers_packaging_schedule.hpl`).
  - **Use Standard Abbreviations**: Prefer short, active verbs over default/verbose step names for pure structural stream endpoints:
    - `Prep` instead of `Select Values` / `Map` (placed right before output)
    - `Read` instead of `Text File Input` / `Table Input`
    - `Write` instead of `Table Output` / `Text File Output`
    - `Get` instead of `System Info` / `Get System Info`
    - `Log` instead of `Write to Log`
  - **Context-Driven Logic Naming (Self-Documenting Pipelines)**:
    Only pure entry/exit/prep endpoints (`Read`, `Prep`, `Write`) should use entity codes or names (e.g., `Read Customer`, `Prep Orders`). All intermediate logic, routing, lookup, and transformation steps must describe **WHAT** business rule or operation they are executing instead of repeating technical codes or generic entity labels.
    _Always keep these under the strict 20-character cap:_
    - **Filter & Routing Rules:**
      - Use `Keep valid parents` instead of `Filter Customer`
      - Use `Has valid location` instead of `Filter Location`
      - Use `FG item codes only` instead of `Filter Item`
    - **String Operations & Formatting:**
      - Use `Trim & Uppercase` instead of `Format Customer`
      - Use `Upper status & UOM` instead of `Format Orders`
    - **Lookups, Joins, & Merges:**
      - Use `Get supplier name` instead of `Join Supplier` or `Lookup Supplier`
      - Use `Match order header` instead of `Stream Lookup Orders`
    - **Calculations & Logic:**
      - Use `Calc gross margin` instead of `Calculator Margin`
      - Use `Flag active users` instead of `Formula Active`
- **AI/Developer Guardrails & Hard Blockers**:
  - **Absolute Refusal Policy**: You are STRICTLY FORBIDDEN from implementing any request that violates any standard defined in this document. Standards are absolute constraints, not guidelines.
  - **Immediate Refusal**: If a request violates these rules, you must halt, refuse the action, cite the specific section of this document, and offer a compliant alternative. Do not execute any file-modifying tools.
  - **Exceptions**: If the developer explicitly acknowledges the violation and insists a second time, you may proceed, but you must document the decision/reason in the `#Story` notepad block.
