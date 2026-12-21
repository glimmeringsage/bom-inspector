[Home](../README.md) · [Download the latest version](https://github.com/glimmeringsage/bom-inspector/releases/latest/download/BOM-Inspector.html)

# User guide

English · [简体中文](guide.zh-CN.md)

Select **English** or **简体中文** at the top. Chinese browser locales start in Simplified Chinese, and other locales start in English. The browser remembers your choice when local storage is available.

The interface, samples, illustrated help, assistant prompts and new reports follow your selection. Switching keeps the imported workbooks and baseline, resets filters and expanded branches, and clears the temporary chat. Original part names, numbers and specifications stay as supplied. The footer links to the author's GitHub profile.

## 1. Import and verify a BOM

Drop one or more Windchill `.xlsx` exports into the window. Select a filename to check the top item, row count and levels. For comparisons, **Set baseline** puts a product in the first column.

![Three sample workbooks and the assembly preview](images/en-import.png)

Columns can be in any order. This example uses a separate level column.

| Part Number | Name | Level | Quantity | Unit |
| --- | --- | ---: | ---: | --- |
| MX-01 | Sample product A | 0 | | |
| CB-100 | System cables | 1 | 1 | ea |
| 0007-01 | Signal cable | 2 | 2 | ea |
| CN.01 | Connector | 2 | 2 | ea |

- Include part numbers and names in the first 50 rows of the sheet as column headings. Store numbers as text to preserve leading zeros. If multiple sheets match, name the intended sheet `Default`.
- Each file can have a different hierarchy. Leading indentation in part numbers takes precedence, followed by numeric levels, cell indentation and Excel row groups. Without these cues, the app shows a flat list.
- If Excel can open a file the browser cannot read, copy the table including headers and paste into the dialog if permitted. Pasting reads text only. Check the preview for lost indentation.
- A skipped level can mean a missing parent or inconsistent indentation. Check the source row in the error message.

## 2. Read the differences

Single roots align as products. All other rows match by part number across each BOM. Repeated occurrences remain separate. A move to a different parent alone does not create a difference.

| Result | Meaning |
| --- | --- |
| Exclusive | Only the named product lists this number. |
| Shared by some | The number appears in a subset of the products. |
| Field changes | Values differ, such as quantity, unit, revision, specification or material. |
| Occurrence count differs | The number of rows differs. Check the quantity and parent multipliers as well. |
| Check expansion | One BOM may omit the children of an assembly. Check what the export included. |

The difference tree retains the parents leading to a change. Open **BOM structure** for all paths. Product quantities multiply the quantities along each path. Totals group matching rows by product, part number and unit. A missing quantity is unknown.

## 3. Ask about a part

Search **BOM structure** for **Dowel pin** and click its name. Select a suggested question to fill the draft. Press **Enter** to send or **Shift + Enter** for a new line.

![Questions about selecting a material and fitting a sample 316L dowel pin](images/en-prompts.png)

| Task | Steps |
| --- | --- |
| Find a part offline | Use **Local lookup** and enter `Find CN.01`. Click **Restore view** to return. |
| Ask a model | Open the gear menu, choose a provider and enter your API key. Review the data sharing terms, authorize the connection, select a model and save. |
| Connect a gateway | Choose **Custom** and enter the protocol and base URL. |
| Dictate a question | Click the microphone, then the check mark to transcribe. Check part numbers before sending. Use × to cancel. |
| Ask a follow-up | By default, recent context includes excerpts from up to three turns. Changing scope, connection, model or language clears the chat. |

The provider must support requests from a local HTML file. Enter a model ID manually if the list is unavailable. Keys and connection settings stay in page memory. Use a restricted key or an approved gateway. Provider retention policies apply to submitted data.

Functional roles are inferred from names, specifications and assembly context. Check drawings, specifications and test results before deciding on substitutions.

## 4. Export

**Export list** saves matching structure rows. **Export report** covers the entire comparison even when filters are active.

| Worksheet | Contents |
| --- | --- |
| BOM Differences | Grouped differences by product and assembly |
| Functions | Likely roles, direct changes and source references |
| Baseline Data | Baseline rows, fields, parents and paths |
| Comparison Data | Other products grouped by source file |

Review all sheets, including collapsed rows, before sharing a report.
