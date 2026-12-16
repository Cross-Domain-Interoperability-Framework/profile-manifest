# CDIF Manifest Profile — Implementation Guide


The **CDIF Manifest profile** (`cdifManifest`) — a simple profile to describe distributions that contain multiple files bundled in a single data download media object for distribution.

# Table of contents

* [Conformance](#conformance)

  * [Validation](#validation)
* [Classes](#classes)

  * [schema:Dataset](#sec-schema-dataset)
  * [MediaObject](#mediaobject)
  * [schema:QuantitativeValue](#schemaquantitativevalue)
  * [spdx:Checksum](#spdxchecksum-1)
* [Value types](#value-types)

  * [Object reference](#object-reference)
* [Provenance of the artefacts](#provenance-of-the-artefacts)

# Conformance

A resource conforms to the CDIF Manifest profile when its catalogue record declares conformance to the profile identifier. The catalogue record is carried on `schema:subjectOf` as a `dcat:CatalogRecord`:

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


# Classes

[^ Back to TOC](#table-of-contents)

The profile adds properties to the dataset and defines the classes that describe the component files inside an archive distribution.

|class|`@type` token|role|
|-|-|-|
|[schema:Dataset](#sec-schema-dataset)|`schema:Dataset`|The described resource. Dataset properties added by the CDIF Manifest Profile.|
|[MediaObject](#mediaobject)|`schema:MediaObject`|A component file inside an archive (bundle) distribution, with no address of its own. An item of the distribution's `schema:hasPart`.|
|[schema:QuantitativeValue](#schemaquantitativevalue)|`schema:QuantitativeValue`|A numeric value with a unit; the value of a MediaObject's `schema:width` and `schema:height`.|
|[spdx:Checksum](#spdxchecksum-1)|`spdx:Checksum`|The checksum of a MediaObject; the value of `spdx:checksum`.|

Values that are structures rather than classes in their own right — object references — are described under [Value types](#value-types).

## schema:Dataset {#sec-schema-dataset}

[^ Back to TOC](#table-of-contents)

Dataset properties added by the CDIF Manifest Profile.

Profile module for packages: the resources that make up a dataset and where to retrieve each of them. Marks the catalogue record as conformant to the CDIF manifest spec (https://w3id.org/cdif/manifest/2.0) and declares `schema:hasPart` in the two places a package needs it — on the `schema:Dataset`, for parts that are independently accessible at their own addresses, and on a `schema:distribution` item, for component files inside an archive (ZIP, etc.) that have no address of their own. The base schema:distribution anyOf [DataDownload, WebAPI] contributed by cdifCore is preserved — this BB only adds property constraints, no new anyOf branch. (Merged from the previous cdifProfile/cdifArchive BB, which held only the $defs for ArchivePart; everything now lives here.)

|property|cardinality|content|
|-|-|-|
|`schema:subjectOf`|**Required**|`schema:Dataset` catalogue record (`dcat:CatalogRecord`)|
|`schema:hasPart`|Optional, repeatable|array of `resourcePartItem`|
|`schema:distribution`|Optional, repeatable|array of distribution items; a bundle distribution carries `schema:hasPart`, an array of `MediaObject`|

### schema:subjectOf

* **Cardinality:** Required
* **Content:** `schema:Dataset` catalogue record (`schema:additionalType` `dcat:CatalogRecord`); see [Conformance](#conformance)
* **Description:** conformance statement in the subjectOf/dcat:catalogRecord must include "dcterms:conformsTo" includes    "https://w3id.org/cdif/manifest/2.0"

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

* **Cardinality:** Optional, Repeatable
* **Content:** array of `resourcePartItem` or `@id` references
* **Description:** describes a part of a composite dataset as a separate resource that is individually accessible

The resources that make up the package, where each is **independently retrievable at its own address**. This is the networked case the profile exists for: a package is "not so much a physical assembly as a list of needed resources and the addresses which can be used to retrieve them".

Type each part for what it is — `schema:Dataset` for data, `schema:CreativeWork` for a codebook, methods document or quality report, `schema:MediaObject` for a browse image. A part may carry its own `schema:distribution`, and may be typed `schema:DataDownload`; an archive part may not.

**Collections.** A dataset with `schema:hasPart` is a collection, so its `@type` also includes `schema:Collection`; so does a part that has parts of its own. A part is an `@id` reference or an inline resource typed as `schema:CreativeWork` or one of its subclasses, and every inline part must be reachable:

* a `schema:Dataset` part needs `@id`, `schema:name`, `schema:identifier`, `schema:license` or `schema:conditionsOfAccess`, and `schema:distribution` or `schema:url`. It needs no catalogue record;
* any other part needs `schema:url` or `schema:distribution`, or `schema:contentUrl` where it is itself a `schema:DataDownload`.

The parts of a part follow the same rules, except inside a download bundle (a part typed `schema:DataDownload`), whose component files have no address of their own.

Where parts are under separate stewardship, put `schema:provider`, `schema:conditionsOfAccess` and `schema:dateModified` **on each part**, since those are exactly what differ and what a consumer needs before planning access.

Use `schema:about` on a part that describes another — a codebook, a data dictionary, a quality report, a metadata sidecar — so a consumer can tell *which* part it documents, rather than only that both are in the package. This is the same relationship OAI-ORE packages express with `cito:documents`; `schema:subjectOf` is its declared inverse.

### schema:distribution

* **Cardinality:** Optional, Repeatable
* **Content:** array of distribution items (`schema:DataDownload` or `schema:WebAPI`, from cdifCore); a bundle distribution carries `schema:hasPart`, an array of [MediaObject](#mediaobject)
* **Description:** specifies how to acquired useful representations of the described resource.

A bundle distribution is marked **positively**, by including `schema:Collection` in its `@type` alongside `schema:DataDownload`. When that marker is present the distribution MUST carry `schema:hasPart` enumerating the member files, each a `schema:MediaObject`. The archive's media type goes in `schema:encodingFormat` and is *not* the trigger — an earlier version keyed off `application/zip`, which meant the rule silently failed to apply to tar, 7z, or any other bundle format.

## MediaObject

[^ Back to TOC](#table-of-contents)

A component file inside an archive (bundle) distribution: an item of that distribution's `schema:hasPart`. It is not independently accessible, so it has no address of its own.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string containing `schema:MediaObject`|
|`schema:name`|**Required**|string|
|`schema:encodingFormat`|Optional, repeatable|array of string|
|`schema:description`|Optional|string|
|`schema:additionalType`|Optional, repeatable|array of string or `schema:DefinedTerm`|
|`schema:contentSize`|Optional|string|
|`schema:width`|Optional|`schema:QuantitativeValue`|
|`schema:height`|Optional|`schema:QuantitativeValue`|
|`schema:about`|Optional, repeatable|array of object reference|
|`spdx:checksum`|Optional|`spdx:Checksum`|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string
* **Description:** must contain "schema:MediaObject", may not contain "schema:DataDownload" since the media objects in the package are not independently downloadable. May include additional types; `cdi:TabularTextDataSet` and `cdi:StructuredDataSet` bring more requirements, described in [Tabular and data-cube parts](#tabular-and-data-cube-parts). For a domain classification of the file, use [schema:additionalType](#schemaadditionaltype), not `@type`.

### schema:name

* **Cardinality:** Required
* **Content:** string
* **Description:** path/filename of the component within the archive.

### schema:description

* **Cardinality:** Optional
* **Content:** string
* **Description:** Description of the file content.

### schema:additionalType

* **Cardinality:** Optional, Repeatable
* **Content:** array of string or `schema:DefinedTerm`
* **Description:** what kind of file this is, beyond its MIME type: for example a calibration file, a browse image or a data dictionary. Each item may be a plain string; a `schema:DefinedTerm` with `schema:inDefinedTermSet` is preferred when the value comes from a controlled vocabulary. Use this rather than `@type`, which says only that the part is a `schema:MediaObject`.

### schema:encodingFormat

* **Cardinality:** Optional, Repeatable
* **Content:** array of string
* **Description:** Type(s) of the media object. MIME type is expected, other classifiers  may be included

### schema:contentSize

* **Cardinality:** Optional
* **Content:** string
* **Description:** File size of the component, preferably a byte count (e.g. "245000"); a size with a unit such as "2.5 MB" is accepted. The same property as a distribution's file size in the Core profile. Earlier drafts used schema:size, a schema:QuantitativeValue; that is no longer part of the profile.

### schema:width

* **Cardinality:** Optional
* **Content:** [schema:QuantitativeValue](#schemaquantitativevalue)
* **Description:** For a raster file, its width in pixels.

### schema:height

* **Cardinality:** Optional
* **Content:** [schema:QuantitativeValue](#schemaquantitativevalue)
* **Description:** For a raster file, its height in pixels.

### schema:about

* **Cardinality:** Optional, Repeatable
* **Content:** array of [object reference](#object-reference)
* **Description:** For metadata sidecar files, references the data file this metadata describes: each item is an object reference to the @id of the data file described by this sidecar.

### spdx:checksum

* **Cardinality:** Optional
* **Content:** [spdx:Checksum](#spdxchecksum-1) object
* **Description:** checksum object contains string value calculated algorithmically from the mediaObject content to allow determination if the object has been corrupted.

### Tabular and data-cube parts

A component file that is itself a data file can say so by adding a data-description type to its `@type`, beside `schema:MediaObject`. The part is then also checked against that type's building block, as a distribution with the same type would be:

|if `@type` also contains|the part must also satisfy|which requires, in short|
|-|-|-|
|`cdi:TabularTextDataSet`|the Tabular Data block (`cdifTabularData`)|at least one `cdif:hasPhysicalMapping`, and exactly one of `cdif:isDelimited` / `cdif:isFixedWidth` stated as `true`|
|`cdi:StructuredDataSet`|the Data Cube block (`cdifDataCube`)|at least one `cdif:hasPhysicalMapping`|

The layout properties (`cdif:delimiter`, `cdif:hasHeader`, `cdif:headerRowCount`, ...) and the mapping classes are described in the Data Description guide: [cdi:TabularTextDataSet](https://github.com/Cross-Domain-Interoperability-Framework/profile-datadescription/blob/main/CDIFDataDescriptionImplementationGuide.md#cditabulartextdataset), [cdi:StructuredDataSet](https://github.com/Cross-Domain-Interoperability-Framework/profile-datadescription/blob/main/CDIFDataDescriptionImplementationGuide.md#cdistructureddataset) and [cdif:hasPhysicalMapping](https://github.com/Cross-Domain-Interoperability-Framework/profile-datadescription/blob/main/CDIFDataDescriptionImplementationGuide.md#cdifhasphysicalmapping). Row and column counts go in `schema:additionalProperty`, with `schema:propertyID` `http://rdf-vocabulary.ddialliance.org/discovery#caseQuantity` and `#variableQuantity`.

A part without either type is checked as a plain `schema:MediaObject` only. A tabular part, shortened from the cdifComplete example:

```json
{
  "@type": ["schema:MediaObject", "cdi:TabularTextDataSet"],
  "@id": "#part-measurements-csv",
  "schema:name": "geochem-measurements.csv",
  "schema:encodingFormat": ["text/csv"],
  "cdif:isDelimited": true,
  "cdif:delimiter": ",",
  "cdif:hasHeader": true,
  "schema:additionalProperty": [
    {
      "@type": ["schema:PropertyValue"],
      "schema:propertyID": [{"@id": "http://rdf-vocabulary.ddialliance.org/discovery#caseQuantity"}],
      "schema:name": "countRows",
      "schema:value": 144
    }
  ],
  "cdif:hasPhysicalMapping": [
    {
      "cdif:index": 0,
      "cdif:physicalDataType": "string",
      "cdif:formatsInstanceVariable": {"@id": "ex:var-sampleID"}
    }
  ]
}
```

## schema:QuantitativeValue

[^ Back to TOC](#table-of-contents)

Object that specifies a numeric value and units of measure; used for schema:width and schema:height. File size is not a QuantitativeValue: it is schema:contentSize, a string.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string containing `schema:QuantitativeValue`|
|`schema:value`|Optional|number|
|`schema:unitText`|Optional|string|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string
* **Description:** must contain "schema:QuantitativeValue"

### schema:value

* **Cardinality:** Optional
* **Content:** number
* **Description:** numeric value (pixels, for width and height).

### schema:unitText

* **Cardinality:** Optional
* **Content:** string
* **Description:** Unit of measure (e.g. 'pixel').

## spdx:Checksum

[^ Back to TOC](#table-of-contents)

The checksum of a component file, used for integrity verification: the value of a MediaObject's `spdx:checksum`.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string containing `spdx:Checksum`|
|`spdx:algorithm`|**Required**|string, [object reference](#object-reference), DefinedTerm, or skos:Concept|
|`spdx:checksumValue`|**Required**|string of hexadecimal digits|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string
* **Description:** must contain "spdx:Checksum"

### spdx:algorithm

* **Cardinality:** Required
* **Content:** string, [object reference](#object-reference), DefinedTerm, or skos:Concept
* **Description:** Name or identifier for the algorithm used to calculate the checksum.

### spdx:checksumValue

* **Cardinality:** Required
* **Content:** string of hexadecimal digits
* **Description:** the checksum, written as hexadecimal digits (`0-9`, `a-f`, `A-F`).

# Value types

[^ Back to TOC](#table-of-contents)

## Object reference

[^ Back to TOC](#table-of-contents)

A reference to a node defined elsewhere, by its `@id`. Object references are **sealed**: `@id` is required and no other property is permitted.

```json
{"@id": "#abc123"}
```

# Provenance of the artefacts

The schema and SHACL files are generated from the canonical source register, [metadataBuildingBlocks](https://github.com/Cross-Domain-Interoperability-Framework/metadataBuildingBlocks):

- `cdifManifestStructuredSchema.json` ← `tools/resolve_schema.py cdifManifest`
- `manifestRules.shacl` ← `tools/validate_shacl.py cdifManifest --emit-shapes`

Source profile directory: `_sources/profiles/cdifProfile/cdifManifest/`.