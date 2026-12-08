# Archive

Files retired from this repository. They are kept for reference and are not validated or published as examples.

| File | What it was | Why retired |
|---|---|---|
| `FeS2-Analysis.cdifprov.json` | A `@graph` of two `schema:Action` / `prov:Activity` nodes from a Galaxy XAS analysis, formerly in `examples/`. | It is a provenance fragment, not a manifest record: no Dataset and no catalog record, and nothing links to it. It passed the schema only because a `{@context, @graph}` root met no requirement. Since every profile's record must carry a catalog record (review K5, mBB 2026-12-02), it cannot validate without inventing a whole record. |
| `reliquaryTest202607.json` | A `schema:Collection` of 26 literature citations, each with a name and a citation string, formerly in `examples/`. | It is not a manifest record: it declares only `complexCitation/0.1`, its root is not a `schema:Dataset`, and its parts have no link, while a collection part must be reachable (mBB decision D69). |
