# iFlowScope 1.0.4 – XSD Studio Guide

<img src="images/logo.png" alt="iFlowScope" width="72" align="right">

XSD Studio is the schema workbench in iFlowScope. It turns a sample message, a spreadsheet or a service definition into an XSD. You can then reshape the schema by drag and drop, validate it, compare it with an earlier version and export it in the formats Cloud Integration needs.

It runs entirely in your browser and opens in its own tab. It does not need a CPI tenant, and nothing is uploaded.

[README](README.md) · [Configuration guide](CONFIG_GUIDE.md) · [Changelog](CHANGELOG.md) · [Report an issue](https://github.com/smavachee/iflowscope/issues)

![XSD Studio](images/xsd-01-studio.png)

---

## Open XSD Studio

Use any of these:

- **Panel:** open the full panel, then go to **Documentation → XSD Studio**. This tab is a launcher. It shows a feature overview, a paste box, and the open iFlow's own XSD, WSDL and EDMX resources, each with an **Open in XSD Studio** button.
- **Toolbar popup:** click the iFlowScope icon, then the **XSD Studio** card.
- **Keyboard:** press **Alt + Shift + X** on any page. You can change the shortcut at `chrome://extensions/shortcuts`.
- **From a payload:** in the payload viewers (for example in Trace), the **XSD** button on an XML or JSON payload sends that payload straight to the studio.

The studio always opens as a full browser tab, not inside the side panel. Since 1.0.3 it opens in **Advanced** mode with the **Grid** canvas (Structure | Occurrence | Type); **Simple** and **Tree** are one click away in the top bar and your choice is remembered on this computer. Since 1.0.4 it starts with both side windows folded; click **Source** or **Properties** at the edge to open them. Since 1.0.2 the Ctrl+K search (Alt + Shift + K) lists it as *Open XSD Studio*, which opens the launcher page.

## The screen at a glance

| Area | What it holds |
|---|---|
| **Top bar** | New · Open · Drafts · Undo / Redo · health chip (✔ Valid, or the error and warning counts) · Fix all · Export ▾ |
| **Source** (left, can be collapsed) | Drop a file, paste text or pick a template; the format selector |
| **Structure** (centre) | The schema tree, the command bar ("Tell XSD Studio what to change…"), a toolbar and Find (Ctrl + F) |
| **Right-hand tabs** | **Properties** (occurrence, restrictions, documentation, XPath) · **Schema** (namespaces, naming) · **Problems** · **Output** · **Compare** · **Test** · **SAP** |
| **Status bar** | Source format, last change, *🔒 Runs locally – nothing leaves your browser*, version |

### Color legend

The legend is shown under the tree.

| Marker | Meaning |
|---|---|
| Navy **R** with a gold ring | Root element |
| Blue **{ }** | Complex element |
| Teal **•** | Simple (leaf) element |
| Magenta **@** | Attribute |
| Type chip color | Type family: text, number, date / time, boolean, other |
| `1` solid | Required, single |
| `0..1` dashed | Optional, single |
| `1..n` filled indigo | Required, repeating |
| `0..n` outlined indigo | Optional, repeating |
| Amber **ns** badge | The node has its own namespace |
| Red row tint | Error |
| Amber row tint | Warning |
| Blue **i** | Information |

## 1. Import and generate

Drop a file on the Source pane (or anywhere on the page), paste text, or pick a template. The format is detected automatically, and you can override it in the format selector.

| Source | Notes |
|---|---|
| **XML** | Repeating siblings become `maxOccurs="unbounded"` |
| **JSON** | Arrays become repeating elements |
| **CSV / TSV** | Choose **data rows** (types inferred from the values) or **definition sheet** (see below) |
| **Excel (.xlsx)** | Same two modes as CSV. The older .xls format is not supported. |
| **Flat file** | Delimited or fixed-width |
| **WSDL** | The inline schema is used |
| **OData EDMX (`$metadata`)** | Entity types become complex types; navigation properties are expanded one level |
| **XSD** | Open an existing schema to edit, validate or compare it |
| **JSON Schema** | Converted to an XSD model |

**Definition sheet mode.** When the columns are *Field / Type / Length / Mandatory / Occurs / Parent* (or similar), each row becomes a node. This makes a spreadsheet interface specification an XSD in one step.

**Several samples.** Import more than one sample and they merge into one structure. A field missing from some samples becomes optional (`minOccurs="0"`).

**Data types** are detected from the sample values: string, integer, decimal, boolean, date, dateTime, time and others, with length, pattern and enumeration facets where the values suggest them. A sample only shows what it contains, so check the types in **Properties** before you rely on them.

**Templates:** CPI sales order, IDoc skeleton (ORDERS05-style), JSON business partner, and an empty schema.

## 2. Restructure

Drag and drop in the tree:

- Drop on the **upper or lower part** of a row to place the node before or after it.
- Drop on the **middle** of a row to place the node inside it.
- Hold **Ctrl** or **Alt** while dropping to copy the node instead of moving it.
- A drop that would put a node inside itself, or under an attribute, is refused.

Everything else is on the toolbar, the right-click menu or the keyboard:

| To | Do this |
|---|---|
| Add a child element | **Insert**, or toolbar **Element** |
| Add an attribute | **Ctrl + Shift + A**, or toolbar **@ Attribute** |
| Rename | **F2** or **Enter**, then type |
| Delete | **Del** |
| Move up or down | **Alt + ↑ / ↓**, or drag |
| Duplicate | **Ctrl + D**, or Ctrl-drag |
| Demote (indent under the previous sibling) | **Tab** |
| Promote (outdent one level) | **Shift + Tab** |
| Wrap nodes in a new parent / remove a parent but keep its children | Right-click → *Wrap in new parent…* / *Dissolve (keep children)* |
| Merge / split | Ctrl + click several nodes → right-click → *Merge*; right-click → *Split…* |
| Flatten a segment (`A/B/C` → `A_B_C`) | Right-click → *Flatten* |
| Unflatten (shared name prefixes become groups) | Right-click → *Unflatten by prefix_* |
| Switch between element and attribute | Right-click → *Convert to attribute* / *Convert to element* |
| Undo / redo | **Ctrl + Z** / **Ctrl + Y** |

### Command bar

Type a change in the command bar (**Ctrl + K**) and press **Run**. These commands work without any AI:

```
rename CustNo to CustomerNumber
make Items repeating
make Comment optional
set Amount to decimal
add element Email as string under Customer
move City under Address
wrap Street, City, Zip in Address
flatten Address
make all optional
standardize names to Pascal
repair namespaces
fix all
```

Click **?** next to the command bar for the full list.

## 3. Occurrences (minOccurs / maxOccurs)

In **Properties**, click a preset (**1..1 required**, **0..1 optional**, **1..n list**, **0..n optional list**) or type `minOccurs` and `maxOccurs` values. A change can apply to the selected node or to all its children. You can also set *nillable*, restrictions (length, digits, range, pattern, enumeration), default and fixed values, and documentation. The node's XPath is shown with a **Copy** button.

## 4. Namespaces and naming (Schema tab)

- Set or change the **target namespace** and its prefix.
- **Add** and **remove** extra namespaces, **rename** a prefix and **merge** namespaces.
- **Standardize:** lower-case, consistent URNs, with an optional pattern such as `urn:mycompany:cpi:{root}`.
- **Repair:** fixes missing or duplicate prefixes and the qualified form.
- **Names:** standardize to PascalCase, camelCase or snake_case. Short acronyms such as *ID* or *VAT* are kept.
- **Types:** convert types in bulk. The studio warns you and drops any facets the new type does not allow.

## 5. Validate and auto-repair

- The **Problems** tab checks the schema while you work. It catches invalid names, duplicate siblings, minOccurs greater than maxOccurs, facets that don't fit the type, empty complex types, namespace issues and SAP / CPI warnings.
- Each problem has a one-click **Fix**. **Fix all** in the top bar applies every available fix at once, and you can undo it.
- The **Test** tab validates an XML instance against the current XSD, and a JSON instance against the generated JSON Schema.

### Export check

Export is always clickable, but nothing is exported from an invalid schema. Before every export the studio regenerates the XSD, parses it again and compares the result with the model. If there are errors, a dialog lists them and offers:

- **Auto-fix and continue:** applies the safe fixes and exports.
- **Show problems:** opens the Problems tab. Errors that need a manual decision are marked there.

## 6. Compare (Compare tab)

Paste or load a baseline XSD. The result lists:

- fields that were **added**, **deleted**, **renamed** or **moved**
- **type** and **occurrence** changes
- **breaking changes** ⚠: a field removed, a field that became required, a narrower type, or a lower maxOccurs

Renames and moves are detected heuristically (same type and position, or a similar name), so review them before you rely on them.

![Compare two schemas](images/xsd-02-compare.png)

## 7. SAP tab

- **IDoc intelligence:** detects IDoc XML, checks the `EDI_DC40` control record, and adds or repairs the IDoc skeleton (`BEGIN` attribute, `SEGMENT` attributes).
- **CPI mapping preparation:** a readiness checklist (namespaces, root, occurrences, names that are not safe for Message Mapping) plus a mapping CSV of the source paths.
- **ESR migration preparation:** produces a PI / PO ESR-style XSD with a named root type and qualified elements, with notes on what changed.

## 8. ✨ AI (optional)

When the optional [Assistant](CONFIG_GUIDE.md#part-b--optional-assistant) is switched on, a **✨ AI** button appears next to the command bar. You can then type free sentences such as *"the customer block should be a list and email optional"*. The AI translates the sentence into the commands above, and the studio shows them in a review dialog. You can edit the commands before they run, and every change can be undone.

Only the **schema outline** is sent to the provider you configured: the target namespace, element and attribute names, types and occurrences. Sample values are never sent. With the Assistant off (the default), the button is hidden and the rule-based command bar works as usual.

## 9. Export

Use the **Export ▾** menu (**Ctrl + E**). The **Output** tab previews each format.

| Output | Notes |
|---|---|
| **XSD** | With nested (anonymous) types or with named complex types |
| **JSON Schema** | Draft 2020-12 |
| **Sample XML / Sample JSON** | For testing mappings and iFlows |
| **Documentation** | Field table with path, type, occurrence and description plus a mapping sheet – as **HTML, Word, Markdown or Print / PDF** (1.0.3). Optional *Document details* (created by, version, reference, purpose, business process) are added to every format |
| **Mapping CSV** | Source paths for mapping specifications |
| **ZIP bundle** | All of the above in one file |

Files are downloaded to your computer. XSD Studio never writes to your tenant.

## Drafts and privacy

Your current work is autosaved in this browser. **Ctrl + S** saves a named draft, and **Drafts** lists the saved ones. Drafts stay in the extension's local storage on this computer. They are not synced or uploaded, and removing the extension deletes them. Nothing is uploaded anywhere. The only exception is the optional ✨ AI button, which sends the schema outline as described above. See [PRIVACY.md](PRIVACY.md).

## Shortcuts

| Keys | Action |
|---|---|
| F2 / Enter | Rename |
| Del | Delete |
| Insert | Add child element |
| Ctrl + Shift + A | Add attribute |
| Tab / Shift + Tab | Demote / promote |
| Alt + ↑ / ↓ | Move up / down |
| Ctrl + D | Duplicate |
| Ctrl + Z / Ctrl + Y | Undo / redo |
| Ctrl + S | Save draft |
| Ctrl + O | Open |
| Ctrl + E | Export |
| Ctrl + K | Command bar |
| Ctrl + F | Find (filters the tree) |
| Alt + Shift + X | Open XSD Studio from any page |

## Known limitations (1.0.1)

- Excel import supports **.xlsx** only. The older .xls format is not supported.
- `import` and `include` references in WSDL and XSD files are not fetched. Only the inline schema is used.
- Nested `xs:choice` and `xs:all` groups are simplified to sequences, and `xs:any` becomes a placeholder.
- Recursive types are cut at the first repeat. `xs:list` and `xs:union` are treated as string.
- There is one target namespace per schema. Extra namespaces are kept as declarations.
- The built-in XML validator checks structure, types, facets and occurrences. It does not check identity constraints (`key`, `keyref`, `unique`).
- JSON Schema validation covers the common subset: type, required, properties, items, enum, pattern, length and range.
- OData navigation properties are expanded one level deep.
- Free-sentence editing needs the optional Assistant. Rule-based commands work without it.
- A schema generated from samples reflects only those samples. Review types and occurrences before use.

---

<sub>SAP, SAP Cloud Integration, SAP Integration Suite, SAP Process Orchestration and SAP NetWeaver Process Integration are trademarks or registered trademarks of SAP SE in Germany and other countries. iFlowScope is an independent tool, not affiliated with or endorsed by SAP SE. Screenshots use fictional schemas.</sub>
