# Annotation tool usability

Rate the **task in the listing**. For example, a viewer can earn green by displaying existing boxes accurately. A labelling app needs a documented way to create and save labels. A converter needs a usable input and output example.

| Rating | Decision |
| --- | --- |
| 🟢 Green | A documented open-source route covers setup through output with accessible inputs and compatible dependencies. No external account or payment is required. A local user or optional hosted edition is fine. |
| 🟡 Yellow | A plausible route exists, but there is a material caveat. Examples include required registration, payment, unclear or restrictive licensing, legacy dependencies, unresolved failures or an extra service needed for the advertised task. |
| 🔴 Red | Evidence confirms a required step is blocked and no working alternative is documented. Examples include a discontinued service with no local edition or an unavailable mandatory checkpoint. |
| Unmarked | A reference guide or a project with too little evidence to judge. Explain uncertainty for projects in the CSV. |

Check alternative installations, mirrors and workarounds before assigning red. Age, an archived repository or a single issue alone cannot establish a blocker. A rating describes a documentation and code review. It does not guarantee compatibility, accuracy or permission to reuse every asset.

## Reading the assessment records

Each row in [USABILITY.csv](USABILITY.csv) records a task, installation path, dependencies, licence, activity, evidence and review date. Repository links point to the reviewed revision where possible. Hosted documentation can change.

* **Deployment and access** distinguish desktop, notebook, library, local server and hosted workflows. Check external accounts, paid plans and required services before uploading imagery.
* **GeoTIFF** distinguishes direct reading, cloud-optimised GeoTIFFs (COGs), tile services and conversion. Ordinary TIFF display alone leaves GeoTIFF support unknown.
* **Georeferencing** records whether output uses pixels, mapped coordinates or separate metadata. Check the coordinate reference system and transform before combining layers.
* **Annotation types and export formats** describe the supported shapes and outputs for the reviewed task. Display-only tools can be useful without export.
* **AI assistance** identifies model features. Check hardware, checkpoints and their terms separately from the application licence.

Use “Unknown” for unconfirmed capabilities and “Not applicable” where a capability is irrelevant. A pixel-only box converter can be green. A map workflow that loses required coordinates needs a caveat or a confirmed blocker.

For new links, use the [contributor LLM prompt](CONTRIBUTING.md#prompt-to-copy) and check the cited evidence before requesting review.
