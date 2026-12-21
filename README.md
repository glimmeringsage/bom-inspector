<div align="center">

# BOM Inspector

English · [简体中文](README.zh-CN.md)

**Inspect an Excel bill of materials or compare several products, assembly by assembly.**

[**Download the single HTML file**](https://github.com/glimmeringsage/bom-inspector/releases/latest/download/BOM-Inspector.html) · [User guide](docs/guide.md) · [Changelog](CHANGELOG.md) · [All releases](https://github.com/glimmeringsage/bom-inspector/releases)

<sub>Windows · Edge / Chrome · Excel .xlsx · Offline comparison · Optional AI assistant</sub>

</div>

![Expanded assembly tree with differences across three fictional products](docs/images/en-compare.png)

## Follow a signal cable

1. Download **BOM-Inspector.html** and open it in Edge or Chrome. Use the language menu at the top to switch between English and Simplified Chinese. No installation, login or API key is needed for local analysis.
2. Click **Load 3 samples → Analyze** and search for **Signal cable**.
3. Expand **System cables**. MX-01 uses two units of part `0007-01`. MX-02 and MX-03 use four each. Click **View** to check the original rows.

The samples are fictional. To explore a single BOM, remove two samples before clicking **Analyze**.

## Questions you can answer locally

| Question | Where to look |
| --- | --- |
| Which parts belong to just one product? | Open **Differences**, filter by **Exclusive** and expand the parent assembly. |
| Did a part simply move? | Matching uses part numbers across each BOM. A change in parent, depth or order alone does not flag a part. Open **BOM structure** to trace the paths. |
| How many connectors does each product use? | In **AI assistant**, select **Local lookup** and enter `Find CN.01`. |
| Which functions might a change affect? | **Functions** links the part and its parent to a likely role and the recorded changes. |
| Can I verify the source? | **Export report** includes the file, row and full path on the source sheets. |

### Five rows, three products

In the samples, connector `CN.01` appears under two assemblies in MX-01 and MX-02. Each product uses two connectors in one assembly and one in the other. MX-03 has a single row with quantity two. **The totals are 3, 3 and 2.**

![Local lookup highlights five occurrences and totals them by product](docs/images/en-lookup.png)

## Where your data goes

- **Local mode** supports import, comparison, lookup and Excel export offline. Reloading clears the BOMs. The browser may retain the language preference and export counter.
- **Online AI** is optional. When you authorize and send a question, your provider can receive the question, scope summary, selected records, query results and recent conversation excerpts.
- **Voice input** depends on browser support and language packs. Confirming online transcription sends the recording to your chosen service. Review the text before sending.

Use approved services for internal data. **Use fictional data for issue reports.** Keep real workbooks, credentials and internal URLs out of public issues.

## Project

The complete application is in [BOM-Inspector.html](BOM-Inspector.html) with ExcelJS embedded. No build step is required. See the [third-party notices](THIRD_PARTY_NOTICES.md). Maintained by [@glimmeringsage](https://github.com/glimmeringsage).
