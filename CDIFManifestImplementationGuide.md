# CDIF Manifest Profile — Implementation Guide


The **CDIF Manifest profile** (`cdifManifest`) — a simple profile to describe distributions that contain multiple files bundled in a single data download media object for distribution.

# Conformance

A resource conforms to the CDIF Manifest profile when its catalog record declares conformance to the profile identifier. The catalog record is carried on `schema:subjectOf` as a `dcat:CatalogRecord`:

```json
"schema:subjectOf": {
  "@id": "https://example.org/metadata/record-1",
  "@type": ["schema:Dataset"],
  "schema:additionalType": [{"@id": "dcat:CatalogRecord"}],
  "schema:about": {"@id": "https://example.org/dataset/1"},
  "dcterms:conformsTo": [
    {"@id": "https://w3id.org/cdif/core/2.0"},
    {"@id": "https://w3id.org/cdif/manifest/2.0"}
  ]
}
```

A record conforming to several profiles lists every profile IRI in `dcterms:conformsTo`.

Other properties added in this profile are optional; conformance requires only that the constraints in the JSON Schema and SHACL rules are satisfied.

## Validation

Two validators ship with this repository:
- **JSON Schema** — `cdifManifestStructuredSchema.json` (Draft 2020-12), generated from the source register.
- **SHACL** — `manifestRules.shacl`, a self-contained shapes graph merged from every composing building block plus the profile-level shapes.

```bash
python FrameAndValidate.py examples/<file>.json --validate \
  --schema cdifManifestStructuredSchema.json --frame <frame.jsonld>
```

Validation is **open-world**: properties not described by the profile are allowed.


# Dataset Properties added by the CDIF Manifest Profile

## schema:Dataset {#sec-schema-dataset}

Profile module for packages: the resources that make up a dataset and where to retrieve each of them. Marks the catalog record as conformant to the CDIF manifest spec (https://w3id.org/cdif/manifest/2.0) and declares `schema:hasPart` in the two places a package needs it — on the `schema:Dataset`, for parts that are independently accessible at their own addresses, and on a `schema:distribution` item, for component files inside an archive (ZIP, etc.) that have no address of their own. The base schema:distribution anyOf [DataDownload, WebAPI] contributed by cdifCore is preserved — this BB only adds property constraints, no new anyOf branch. (Merged from the previous cdifProfile/cdifArchive BB, which held only the $defs for ArchivePart; everything now lives here.)

### schema:subjectOf
- (required) conformance statement in the subjectOf/dcat:catalogRecord must include "dcterms:conformsTo" includes    "https://w3id.org/cdif/manifest/2.0"

### Which `schema:hasPart` is this?

`schema:hasPart` carries four different meanings in CDIF, with a different item shape in each. **What disambiguates them is the object the property sits on** — nothing in the property itself — so a consumer walking a graph has to track where it is.

| on this object | the parts are | shape |
|---|---|---|
| `schema:Dataset` | package members, independently accessible, each at its own address | `resourcePartItem` (this profile) |
| a `schema:distribution` item | component files inside an archive, with no address of their own | `archivePartItem` (this profile) |
| `schema:instrument` | sub-components of an instrument system | `InstrumentComponent` (instrument BB) |
| a bioschemas `ComputationalWorkflow` | sub-workflows and component tools | inline (bioschemas BB) |

The first two are the pair most easily confused. **The test is whether a part can be retrieved on its own.** If it can, it belongs on the Dataset and may be typed `schema:DataDownload`. If it can only be reached by unpacking something else, it belongs on the distribution and **must not** be typed `schema:DataDownload`, because there is nothing to download it from.

### schema:hasPart

The resources that make up the package, where each is **independently retrievable at its own address**. This is the networked case the profile exists for: a package is "not so much a physical assembly as a list of needed resources and the addresses which can be used to retrieve them".

- **Cardinality:** Optional
- **Content:** array of `resourcePartItem`
- **Description:** describes a part of a composite dataset as a separate resource that is individually accessible

Type each part for what it is — `schema:Dataset` for data, `schema:CreativeWork` for a codebook, methods document or quality report, `schema:MediaObject` for a browse image. A part may carry its own `schema:distribution`, and may be typed `schema:DataDownload`; an archive part may not.

Where parts are under separate stewardship, put `schema:provider`, `schema:conditionsOfAccess` and `schema:dateModified` **on each part**, since those are exactly what differ and what a consumer needs before planning access.

Use `schema:about` on a part that describes another — a codebook, a data dictionary, a quality report, a metadata sidecar — so a consumer can tell *which* part it documents, rather than only that both are in the package. This is the same relationship OAI-ORE packages express with `cito:documents`; `schema:subjectOf` is its declared inverse.

### schema:distribution
A bundle distribution is marked **positively**, by including `schema:Collection` in its `@type` alongside `schema:DataDownload`. When that marker is present the distribution MUST carry `schema:hasPart` enumerating the member files, each a `schema:MediaObject`. The archive's media type goes in `schema:encodingFormat` and is *not* the trigger — an earlier version keyed off `application/zip`, which meant the rule silently failed to apply to tar, 7z, or any other bundle format. 
- **Cardinality:** Optional
- **Description:** specifies how to acquired useful representations of the described resource.

# Class Definitions

## MediaObject

### /@type
-  (Required) May include additional types for categorization.  type: array of string, must contain "schema:MediaObject", may not contain "schema:DataDownload" since the media objects in the package are not independently downloadable.
### schema:name":
- (Required) path/filename of the component within the archive. Type: string
### schema:description
- Description of the file content. Type: string
### schema:encodingFormat
- Type(s) of the media object. type: array of string. MIME type is expected, other classifiers  may be included
### schema:contentSize
- File size of the component, preferably a byte count (e.g. "245000"); a size with a unit such as "2.5 MB" is accepted. type: string. The same property as a distribution's file size in the Core profile. Earlier drafts used schema:size, a schema:QuantitativeValue; that is no longer part of the profile.
### schema:width
- For a raster file, its width in pixels. type: [schema:QuantitativeValue](#schemaquantitativevalue).
### schema:height
- For a raster file, its height in pixels. type: [schema:QuantitativeValue](#schemaquantitativevalue).
### schema:about
- For metadata sidecar files, references the data file this metadata describes. type: array of object reference to the @id of the data file described by this sidecar.
### spdx:checksum
- checksum object contains string value calculated algorithmically from the mediaObject content to allow determination if the object has been corrupted. type: spdx:Checksum object.


## schema:QuantitativeValue
- object that specifies a numeric value and units of measure; used for schema:width and schema:height. File size is not a QuantitativeValue: it is schema:contentSize, a string.
### @type
- type: array of string, must contain "schema:QuantitativeValue"
### schema:value
- numeric value (pixels, for width and height). type: number
### schema:unitText
- Unit of measure (e.g. 'pixel'). type: string

				
## spdx:Checksum

### @type
- (Required) type: array of string, must contain "spdx:Checksum"
### spdx:algorithm
- (Required) Name or identifier for the algorithm used to calculate the checksum. type: string
### spdx:checksumValue
- (required) the checksum string. type: string

# Provenance of the artifacts

The schema and SHACL files are generated from the canonical source register, [metadataBuildingBlocks](https://github.com/Cross-Domain-Interoperability-Framework/metadataBuildingBlocks):

- `cdifManifestStructuredSchema.json` ← `tools/resolve_schema.py cdifManifest`
- `manifestRules.shacl` ← `tools/validate_shacl.py cdifManifest --emit-shapes`

Source profile directory: `_sources/profiles/cdifProfile/cdifManifest/`.