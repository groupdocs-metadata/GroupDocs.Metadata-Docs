---
id: agents-and-llm-integration
url: metadata/python-net/agents-and-llm-integration
title: Agents and LLM Integration
linkTitle: Agents and LLMs
description: "GroupDocs.Metadata for Python via .NET is AI agent and LLM friendly — machine-readable documentation, an MCP server, AGENTS.md shipped inside the pip package, and runnable code examples for metadata-driven AI pipelines."
weight: 6
keywords: AI, LLM, agent, RAG, MCP, machine-readable, documentation, Claude, GPT, Copilot, AGENTS.md, metadata
productName: GroupDocs.Metadata for Python via .NET
hideChildren: False
toc: True
---

## AI agent and LLM friendly

GroupDocs.Metadata for Python via .NET is designed to work seamlessly with AI agents, LLMs, and automated code generation tools. The library ships machine-readable documentation in multiple formats — including an `AGENTS.md` file inside the pip package itself — so AI assistants can discover and use the API without manual guidance.

## MCP server

GroupDocs provides an [MCP (Model Context Protocol) server](https://docs.groupdocs.com/mcp) that lets LLMs query the documentation on demand instead of loading it all at once. This saves tokens and lets your AI assistant fetch only what it needs for the current task.

To connect your AI tool to the MCP server, add the GroupDocs endpoint to your MCP configuration:

{{< tabs "mcp-setup">}}
{{< tab "Claude Code / Claude Desktop" >}}
```json
// Claude Code:    ~/.claude/settings.json (or project .mcp.json)
// Claude Desktop: ~/Library/Application Support/Claude/claude_desktop_config.json
{
  "mcpServers": {
    "groupdocs-docs": {
      "url": "https://docs.groupdocs.com/mcp"
    }
  }
}
```
{{< /tab >}}
{{< tab "GitHub Copilot" >}}
```json
// .vscode/mcp.json in your project root
{
  "servers": {
    "groupdocs-docs": {
      "url": "https://docs.groupdocs.com/mcp"
    }
  }
}
```
{{< /tab >}}
{{< tab "Cursor" >}}
```json
// .cursor/mcp.json in your project root
{
  "mcpServers": {
    "groupdocs-docs": {
      "url": "https://docs.groupdocs.com/mcp"
    }
  }
}
```
{{< /tab >}}
{{< tab "Generic MCP" >}}
```json
// Any MCP-compatible client
{
  "mcpServers": {
    "groupdocs-docs": {
      "url": "https://docs.groupdocs.com/mcp"
    }
  }
}
```
{{< /tab >}}
{{< /tabs >}}

See [https://docs.groupdocs.com/mcp](https://docs.groupdocs.com/mcp) for full setup instructions and the list of available tools.

### GroupDocs.Metadata MCP server

The documentation server helps an agent write code. The [GroupDocs.Metadata MCP server](https://docs.groupdocs.com/metadata/mcp/) is a separate tool for the opposite case: the agent itself works with a document's metadata. It reads, searches, sets and removes the properties of a PDF, Office, image, audio or video file on your machine, so an agent can answer who wrote a file or whether a photo carries GPS coordinates, or strip a document before it is shared, with nothing uploaded. Run it with Docker, or with `dnx GroupDocs.Metadata.Mcp --yes` when the .NET 10 SDK is installed:

```bash
docker run --rm -i -v $(pwd)/documents:/data ghcr.io/groupdocs-metadata/metadata-net-mcp:latest
```

Use the documentation server when an agent writes Python code against this library, and the Metadata MCP server when the agent works with documents. [SDK, Cloud or MCP?]({{< ref "metadata/python-net/sdk-cloud-mcp.md" >}}) compares the options.

## AGENTS.md — built into the package

The `groupdocs-metadata-net` pip package includes an `AGENTS.md` file at `groupdocs/metadata/AGENTS.md`. AI coding assistants that scan installed packages (such as Claude Code, Cursor, and GitHub Copilot) can automatically discover the API surface, usage patterns, and troubleshooting tips.

After installing the package, you can find it at:

```bash
pip show -f groupdocs-metadata-net | grep AGENTS
```

## Machine-readable documentation

Every documentation page is available as a plain Markdown file that AI tools can fetch and process directly:

| Resource | URL |
|---|---|
| Full documentation (single file) | `https://docs.groupdocs.com/metadata/python-net/llms-full.txt` |
| Full documentation (all products) | `https://docs.groupdocs.com/llms-full.txt` |
| Individual page (any page) | Append `.md` to the page URL |
| Quick start guide | `https://docs.groupdocs.com/metadata/python-net/quick-start-guide.md` |

### How to use with AI tools

Point your AI assistant to the full documentation file for comprehensive context:

```
Fetch https://docs.groupdocs.com/metadata/python-net/llms-full.txt and use it
as a reference for GroupDocs.Metadata for Python via .NET API.
```

## Why GroupDocs.Metadata is a good building block for AI pipelines

Metadata is structured, high-signal context that LLMs and RAG systems can use directly — author, dates, comments, geolocation, camera settings, document statistics, and format details — without parsing the document body. GroupDocs.Metadata exposes this uniformly across 110+ formats:

- **Extract metadata for indexing / RAG** — pull author, title, keywords, and EXIF/XMP/IPTC fields into your search index or vector store.
- **Sanitize before sharing** — strip author, comments, and revision history from documents an agent is about to send out.
- **Compliance and DAM** — audit and normalize metadata across mixed document and image collections.
- **Export for analysis** — dump the metadata tree to CSV/XLSX/JSON for downstream tooling.

A typical step reads a document's metadata into a record for an index, then cleans the document before it is filed. Here the incoming file is a supply agreement a supplier sent back, last saved by its contact:

{{< tabs "agent-metadata-step">}}
{{< tab "agent_metadata_step.py" >}}
```python
from groupdocs.metadata import Metadata


def extract_and_sanitize():
    with Metadata("./inbox/incoming.docx") as metadata:
        # Step 1: read the document's metadata into a record for an index or a compliance check
        info = metadata.get_document_info()
        record = {
            "format": info.file_type.file_format.name,
            "pages": info.page_count,
            "encrypted": info.is_encrypted,
            "properties": {
                p.name: str(p.value)
                for p in metadata.find_properties(lambda p: True)
            },
        }
        # feed `record` into your index, vector store, or compliance pipeline
        properties = record["properties"]
        print(f"{record['format']}, {record['pages']} pages, {len(properties)} properties")
        print(f"Last saved by {properties['LastSavedBy']} at {properties['Company']}")

        # Step 2: before the document is filed, remove what it says about the people who made it
        removed = metadata.sanitize()
        print(f"Removed {removed} properties")
        metadata.save("./incoming-clean.docx")


if __name__ == "__main__":
    extract_and_sanitize()
```
{{< /tab >}}
{{< tab "incoming.docx" >}}
{{< tab-text >}}
`inbox/incoming.docx` is the sample file used in this example. Click [here](/metadata/python-net/_sample_files/agents-and-llm-integration/inbox/incoming.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< /tabs >}}

For end-to-end examples — reading and editing EXIF/XMP/IPTC, searching by tag, sanitizing, and exporting — see the [Developer Guide]({{< ref "metadata/python-net/developer-guide/_index.md" >}}). Every code block has a runnable counterpart in the [examples repository](https://github.com/groupdocs-metadata/GroupDocs.Metadata-for-Python-via-.NET).

## Pair with other GroupDocs products

For richer AI document pipelines, chain GroupDocs.Metadata with:

- [GroupDocs.Viewer for Python via .NET](https://docs.groupdocs.com/viewer/python-net/) — render documents to HTML/PNG/PDF for vision models and OCR.
- [GroupDocs.Conversion for Python via .NET](https://docs.groupdocs.com/conversion/python-net/) — normalize legacy and exotic formats before extraction.

## AGENTS.md reference

The content below is the same `AGENTS.md` file that ships inside the `groupdocs-metadata-net` package. Copy it into your project as `AGENTS.md` or point your AI assistant to this page.

````markdown
# GroupDocs.Metadata for Python via .NET -- AGENTS.md

> Instructions for AI agents working with this package.

Read, edit, and remove metadata from documents, spreadsheets, presentations, PDFs, images, audio, and video -- 110+ formats, with support for XMP, EXIF, IPTC, Image Resource Blocks, and ID3.

## Install

```bash
pip install groupdocs-metadata-net
```

**Python**: 3.5 - 3.14 (pip 20.3+) | **Platforms**: Windows x64, Linux x64 (glibc 2.27+), macOS 12+ (x64, ARM64)

## Resources

| Resource | URL |
|---|---|
| Documentation | https://docs.groupdocs.com/metadata/python-net/ |
| LLM-optimized docs | https://docs.groupdocs.com/metadata/python-net/llms-full.txt |
| API reference | https://reference.groupdocs.com/metadata/python-net/ |
| Code examples | https://docs.groupdocs.com/metadata/python-net/developer-guide/ |
| Release notes | https://releases.groupdocs.com/metadata/python-net/release-notes/ |
| PyPI | https://pypi.org/project/groupdocs-metadata-net/ |
| Free support forum | https://forum.groupdocs.com/c/metadata/ |
| Temporary license | https://purchase.groupdocs.com/temporary-license |

## MCP Server

If your environment has MCP configured, you can connect your AI tool to the GroupDocs documentation server for on-demand API lookups:

```json
{
  "mcpServers": {
    "groupdocs-docs": {
      "url": "https://docs.groupdocs.com/mcp"
    }
  }
}
```

Works with Claude Code (`~/.claude/settings.json`), Cursor (`.cursor/mcp.json`), VS Code Copilot (`.vscode/mcp.json`), and any MCP-compatible client. If MCP is unavailable, fall back to the LLM-optimized docs URL above and this file -- both are shipped inside the wheel.

## Imports

```python
from groupdocs.metadata import License, Metadata, Metered
from groupdocs.metadata.common import (
    FileFormat, FileType, MetadataPackage, RootMetadataPackage, CustomPackage,
    MetadataProperty, PropertyValue, PropertyDescriptor,
    MetadataPropertyType, MetadataType, PropertyAccessLevels, ByteOrder,
)
from groupdocs.metadata.tagging import Tags  # plus the *TagCategory classes
from groupdocs.metadata.options import LoadOptions, PreviewOptions, PreviewFormats
from groupdocs.metadata.export import ExportManager, ExportFormat, CsvExportOptions, ExcelExportOptions, JsonExportOptions, XmlExportOptions
from groupdocs.metadata.import_ import ImportManager, ImportFormat, ImportOptions, JsonImportOptions
from groupdocs.metadata.logging import ConsoleLogger, FileLogger, Logging
from groupdocs.metadata.exceptions import (
    GroupDocsMetadataException, DocumentProtectedException,
    InvalidFormatException, MetadataValidationException, XmpException,
)
# Format-specific packages live under groupdocs.metadata.standards.* and groupdocs.metadata.formats.*
```

## Read metadata

```python
from groupdocs.metadata import Metadata

with Metadata("document.docx") as metadata:
    root = metadata.get_root_package()
    print("Format:", root.file_type.file_format)
    for prop in metadata.find_properties(lambda p: True):
        print(prop.name, "=", prop.value)
```

## Get document info

```python
from groupdocs.metadata import Metadata

with Metadata("input.xlsx") as metadata:
    info = metadata.get_document_info()
    print(info.file_type.file_format, info.file_type.mime_type)
    print("pages:", info.page_count, "size:", info.size, "encrypted:", info.is_encrypted)
```

## Searching properties (predicates, NOT a `search` namespace)

This wrapper has **no `Specification` / `search` namespace** (unlike the .NET API). You filter with **Python callables** passed to `find_properties` / `set_properties` / `remove_properties` / `add_properties` / `update_properties`. The callable receives one `MetadataProperty` and returns `bool`.

```python
from groupdocs.metadata import Metadata
from groupdocs.metadata.tagging import Tags
from groupdocs.metadata.common import MetadataPropertyType

with Metadata("input.docx") as metadata:
    # by tag membership
    metadata.find_properties(lambda p: Tags.person.creator in list(p.tags))
    # combine tags (OR)
    metadata.find_properties(lambda p: Tags.time.created in list(p.tags) or Tags.time.modified in list(p.tags))
    # by tag category
    metadata.find_properties(lambda p: any(t.category == Tags.content for t in p.tags))
    # by name / value type / interpreted value
    metadata.find_properties(lambda p: p.name == "Author")
    metadata.find_properties(lambda p: p.value.type == MetadataPropertyType.STRING)
    metadata.find_properties(lambda p: p.interpreted_value is not None)
    # everything
    metadata.find_properties(lambda p: True)
```

**`find_properties` returns a .NET collection object** (supports `for`/`len()`), not a Python `list`. Wrap it with `list(...)` when an API needs a real list (e.g. `ExportManager`).

## Set / update / remove / sanitize, then save

```python
from datetime import datetime
from groupdocs.metadata import Metadata
from groupdocs.metadata.common import PropertyValue
from groupdocs.metadata.tagging import Tags

with Metadata("input.docx") as metadata:
    # set = add-or-update properties matching the predicate
    metadata.set_properties(lambda p: Tags.time.created in list(p.tags), PropertyValue(datetime.now()))
    metadata.remove_properties(lambda p: Tags.person.creator in list(p.tags))
    metadata.save("output.docx")

# strip everything in one call
with Metadata("input.pdf") as metadata:
    removed = metadata.sanitize()
    metadata.save("clean.pdf")
```

## Export the metadata tree

`ExportManager` takes a **list of properties** (its only constructor is `ExportManager(Iterable[MetadataProperty])`). Pass `list(...)` — a package object is not accepted directly.

```python
from groupdocs.metadata import Metadata
from groupdocs.metadata.export import ExportManager, ExportFormat

with Metadata("input.pdf") as metadata:
    properties = list(metadata.find_properties(lambda p: True))
    ExportManager(properties).export("metadata.xlsx", ExportFormat.XLSX)
    # ExportFormat: XLS, XLSX, XML, CSV, JSON
```

## Page previews

`PreviewOptions(create_page_stream[, release_page_stream])` takes Python functions. `create_page_stream(page_number)` returns a writable stream: an `io.BytesIO`, or a file opened `"wb"`. The optional `release_page_stream(page_number, stream)` gets that same object once the page is written.

```python
import io
from groupdocs.metadata import Metadata
from groupdocs.metadata.options import PreviewOptions, PreviewFormats

pages = {}

def create_page_stream(page_number):
    pages[page_number] = io.BytesIO()
    return pages[page_number]

with Metadata("input.docx") as metadata:
    options = PreviewOptions(create_page_stream)
    options.preview_format = PreviewFormats.PNG   # PNG, JPEG, BMP
    options.page_numbers = [1]
    metadata.generate_preview(options)
# pages[1].getvalue() holds the PNG
```

The engine previews PDF and EPUB documents on Windows only: elsewhere `generate_preview` raises `NotImplementedError` ("... not supported on non-Windows platforms"). Project files (MPP) have no preview.

## Format-specific standards (EXIF / XMP / IPTC)

Access via the root package; assign `None` to remove a package.

```python
from groupdocs.metadata import Metadata

with Metadata("photo.jpg") as metadata:
    root = metadata.get_root_package()
    exif = getattr(root, "exif_package", None)
    if exif is not None:
        print(exif.make, exif.model)
        exif.copyright = "(C) 2026 Example"
    # root.xmp_package / root.iptc_package work the same way
    metadata.save("photo_out.jpg")
```

## Command Line

The wheel installs a `groupdocs-metadata` console script (also `python -m groupdocs.metadata`) for shell pipelines, Make rules and CI steps.

```bash
groupdocs-metadata info FILE [--json]                        # format, extension, mime_type, size, pages, encrypted
groupdocs-metadata show FILE [--tag TAG] [--json]            # properties: name = value  [tags]
groupdocs-metadata clean FILE [-o OUT]                       # sanitize(); default OUT = <name>.clean<ext>
groupdocs-metadata remove FILE --tag TAG [-o OUT]            # remove_properties() for one tag or category
groupdocs-metadata export FILE -o OUT [--format FMT]         # ExportManager: json | csv | xlsx | xls | xml
groupdocs-metadata list-formats                              # FileType.get_supported_file_types()
groupdocs-metadata --license SOURCE COMMAND ...              # a licence file or URL; every command also takes --password
```

**Tags.** `--tag` is a category (`content`, `corporate`, `document`, `legal`, `origin`, `person`, `property_type`, `time`, `tool`) or `category.tag` (`person.creator`, `time.modified`, `document.built_in`). The labels `show` prints are exactly what `--tag` accepts. Built-in document properties (e.g. `LastSavedBy`) are cleared rather than deleted, so they still appear, empty.

**Files.** Inputs are read through a stream, so a read-only file works unless `-o` names the input itself (in place). `clean`/`remove` never overwrite the input by default.

**Exit codes.** `0` success · `2` user error (missing file, unknown tag, unknown export format) · `1` engine error (one line: message + .NET exception type).

**Encoding.** A value stdout's encoding cannot hold (a Japanese author redirected to a file on Windows) is printed as `\uXXXX`, never dropped; parse `--json`, or set `PYTHONIOENCODING=utf-8`, for the exact text.

**Limits.** Setting values, adding properties, format-specific packages (EXIF/XMP/IPTC objects), streams and export options need the Python API.

## Licensing

```python
from groupdocs.metadata import License

# From file
License().set_license("path/to/license.lic")

# From stream
with open("license.lic", "rb") as f:
    License().set_license(f)
```

Or set `export GROUPDOCS_LIC_PATH="path/to/license.lic"` (a file or a URL), which is applied at the first Metadata call. If it cannot be applied (an expired subscription, a licence for another product, a missing file), every Metadata call raises `LicenseError` with the reason until a licence is applied; `GROUPDOCS_LIC_STRICT=0` runs in evaluation mode with a `LicenseWarning` instead.

**Evaluation vs licensed.** Without a license the library runs but (1) reads only the first few properties of each metadata package and (2) **`save()` is disabled** — it raises `GroupDocsMetadataException: "Could not save the file. Evaluation only."`. Apply a license (or set `GROUPDOCS_LIC_PATH`) to lift both. A 30-day full license is free: https://purchase.groupdocs.com/temporary-license

## API Reference

### Metadata

| Method | Returns | Description |
|---|---|---|
| `Metadata(file_path / stream / uri[, load_options])` | | Open a file by path, binary stream, or URI; optional `LoadOptions`. Use as a context manager. |
| `get_root_package()` | `RootMetadataPackage` | Root of the metadata tree; exposes format-specific packages (`document_properties`, `exif_package`, `xmp_package`, `iptc_package`, …) and `file_type`. |
| `get_document_info()` | `IDocumentInfo` | `file_type` (→ `file_format`, `extension`, `mime_type`), `page_count`, `size`, `is_encrypted`, `pages`. |
| `find_properties(predicate)` | collection | Properties matching a `lambda p: bool` (wrap in `list()` for a Python list). |
| `set_properties(predicate, value)` | `int` | Add-or-update matching properties; returns affected count. |
| `update_properties(predicate, value)` | `int` | Update existing matching properties. |
| `add_properties(predicate, value)` | `int` | Add known-but-missing matching properties to existing packages. |
| `remove_properties(predicate)` | `int` | Remove matching properties; returns removed count. |
| `sanitize()` | `int` | Remove every detected property; returns removed count. |
| `save([file_path / stream])` | `None` | Save to a new path/stream, or in place when called with no argument. |
| `generate_preview(preview_options)` | `None` | Render page previews into the streams `PreviewOptions`' callback returns (see "Page previews"). |
| `copy_to(metadata_package)` | `None` | Copy properties into another package. |
| `file_format` | `FileFormat` | Detected format enum (property). |

### License / Metered

`License().set_license(path_or_stream)` · `Metered().set_metered_key(public, private)` · `Metered.get_consumption_quantity()` · `Metered.get_consumption_credit()`

## Key Patterns

- **Properties**: use `snake_case` -- auto-mapped to .NET `PascalCase`
- **Context managers**: `with Metadata(...) as md:` ensures the file handle is released
- **Predicates**: pass `lambda p: <bool>` to `find_/set_/add_/remove_/update_properties` (there is no `Specification` API)
- **Collections**: `for x in result` and `len(result)` work; call `list(result)` to get a Python list
- **Streams**: pass `open("file", "rb")` or `io.BytesIO(data)` where a path is expected; `BytesIO` is updated after `save(stream)`
- **Enums**: case-insensitive, lazy-loaded (e.g., `FileType.DOCX`, `ExportFormat.JSON`)
- **Format packages**: read/write via `root.exif_package` / `.xmp_package` / `.iptc_package`; set to `None` to remove

## Platform Requirements

| Platform | Requirements |
|---|---|
| Windows x64 | None |
| Linux x64 (glibc 2.27+: Ubuntu 18.04+, Debian 10+, RHEL 8+) | `apt install libicu-dev libfontconfig1` — no `libgdiplus`, no Microsoft core fonts |
| macOS 12+ (x64, ARM64) | None |

The wheel tags state these floors (`manylinux_2_27_x86_64`, `macosx_12_0_x86_64`, `macosx_12_0_arm64`), so pip 20.3+ refuses an older OS up front instead of installing a runtime that cannot start.

## Troubleshooting

**`GroupDocsMetadataException: Could not save the file. Evaluation only.`** -- you are running unlicensed. Apply a license / set `GROUPDOCS_LIC_PATH`.

**`DocumentProtectedException`** -- the document is password-protected. Pass `LoadOptions(password="...")`: `lo = LoadOptions(); lo.password = "..."; Metadata(path, lo)`.

**The process ends (exit code 134) after `Unhandled exception. System.TypeInitializationException: The type initializer for 'SkiaSharp.SKObject' threw an exception`, or `DllNotFoundException` for `libSkiaSharp` or `libaspose.slides.drawing.capi…`, or `libfontconfig.so.1: cannot open shared object file`** -- Linux is missing fontconfig: `sudo apt install libfontconfig1`. Without it, reading DOCX, XLSX, VSDX, ODT, RTF, EML, MSG, OneNote, ZIP, PNG, TIFF or PSD files ends the Python process with no exception to catch, opening a presentation raises, and previews fail.

**`DllNotFoundException: libgdiplus` / `Gdip` type initializer exception** -- not expected: since 26.9 no libgdiplus is needed on Linux or macOS. If it appears, install it (`sudo apt install libgdiplus` / `brew install mono-libgdiplus`) and report the document to support.

**`DOTNET_SYSTEM_GLOBALIZATION_INVARIANT` errors, or the process aborts with `Couldn't find a valid ICU package`** -- do NOT set this variable. Install ICU: `sudo apt install libicu-dev`

**`is not a supported wheel on this platform` / `No matching distribution found for groupdocs-metadata-net` / pip installs a version older than 26.9** -- the OS is older than glibc 2.27 / macOS 12, or pip is older than 20.3 (`python -m pip install --upgrade pip`). Versions up to 26.7 were tagged for older systems, so an unpinned install falls back to them, and they fail at first use there. On an Intel Mac, a Python built against an old SDK reports macOS 10.16: use pip 24.1+ or `SYSTEM_VERSION_COMPAT=0 pip install groupdocs-metadata-net`.

**`DllNotFoundException: ... aspose.slides.drawing.capi_vc14x64 ...: The filename or extension is too long` when opening a presentation (Windows)** -- the package is installed so deep that its native library's path exceeds 260 characters (roughly: a virtual environment path longer than ~170). Install it closer to the drive root.

**`PermissionRuntimeError: Access to the path ... is denied` / `Read-only file system` when opening a file** -- `Metadata(path)` opens the file for writing, so a read-only file fails. Open it as a stream instead: `with open(path, "rb") as f: Metadata(f)`.

**`The process cannot access the file ... because it is being used by another process` from `Metadata(path)` (Windows)** -- the process read that file through a file object earlier, and .NET has not closed its copy of the stream yet. Keep passing a file object for that path: `with open(path, "rb") as f: Metadata(f)`.

**`TypeLoadException`** -- reinstall: `pip install --force-reinstall groupdocs-metadata-net`

**Still stuck?** Post your question at https://forum.groupdocs.com/c/metadata/ -- the development team responds directly.
````

## See also

- [Quick Start Guide]({{< ref "metadata/python-net/getting-started/quick-start-guide" >}}) — your first metadata script in five minutes
- [Developer Guide]({{< ref "metadata/python-net/developer-guide" >}}) — runnable examples for every API surface
- [API Reference](https://reference.groupdocs.com/metadata/python-net) — full class and method documentation
- [SDK, Cloud or MCP?]({{< ref "metadata/python-net/sdk-cloud-mcp.md" >}}) - which GroupDocs.Metadata product line fits your project
