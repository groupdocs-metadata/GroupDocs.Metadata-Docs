---
id: home
url: metadata/python-net
title: GroupDocs.Metadata for Python via .NET
linkTitle: GroupDocs.Metadata for Python
weight: 1
description: "Native Python library that reads, edits, and removes the metadata of documents, images, audio, video, and other files: document properties, EXIF, IPTC, XMP, ID3 tags, and more, entirely on-premise."
keywords: GroupDocs.Metadata, Python via .NET, metadata, read metadata, edit metadata, remove metadata, sanitize, EXIF, IPTC, XMP, ID3, document properties, PDF, DOCX, XLSX, PPTX, JPEG, MP3, on-premise, Windows, Linux, macOS
productName: GroupDocs.Metadata for Python via .NET
hideChildren: True
toc: True
structuredData:
    showOrganization: True
---

<img src="/logo/128x128/groupdocs-metadata-python.png" alt="groupdocs-metadata-python-net-home" align="left" style="width:110px; margin: 0 30px 30px 0"/>

<img src="https://img.shields.io/pypi/v/groupdocs-metadata-net?label=GroupDocs.Metadata%20PyPI" alt="PyPI package">
<img src="https://img.shields.io/pypi/dm/groupdocs-metadata-net?label=pypi%20downloads" alt="PyPI downloads">

{{< button style="primary" link="https://releases.groupdocs.com/metadata/python-net/release-notes/" >}} <svg class="gdoc-icon gdoc-product-doc__btn-icon"><use xlink:href="/img/groupdocs-stack.svg#document"></use></svg> Release notes {{< /button >}}
{{< button style="primary" link="https://pypi.org/project/groupdocs-metadata-net/" >}} {{< icon "gdoc_download" >}} Download from PyPI {{< /button >}}
{{< button style="primary" link="https://products.groupdocs.app/metadata/total" >}} <svg class="gdoc-icon gdoc-product-doc__btn-icon"><use xlink:href="/img/groupdocs-stack.svg#app"></use></svg> Online app {{< /button >}}

[GroupDocs.Metadata for Python via .NET](https://products.groupdocs.com/metadata/python-net/) is a metadata management API that reads, edits, and removes the metadata of documents, images, audio, video, and other files: document properties, EXIF, IPTC, and XMP, ID3 tags, and the hidden details a file keeps about the people who made it. It works the same way whatever the format, without Microsoft Office, Adobe Acrobat, or any other third-party application.

<div style="clear:left"></div>

## Quick example

{{< tabs "quick-example">}}
{{< tab "Python" >}}
```python
from groupdocs.metadata import Metadata
from groupdocs.metadata.tagging import Tags

# Find every property that names a person, wherever the format keeps it
with Metadata("input.docx") as metadata:
    people = metadata.find_properties(lambda p: any(tag.category == Tags.person for tag in p.tags))
    for prop in people:
        print(f"{prop.name}: {prop.value}")
```
{{< /tab >}}
{{< tab "input.docx" >}}
{{< tab-text >}}
`input.docx` is the sample file used in this example. Click [here](/metadata/python-net/_sample_files/input.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "quick.txt" >}}  
```text
Author: Lena Park
LastSavedBy: Amara Osei
Manager: Grace Holloway
dc:creator: Lena Park
CommentAuthor: Amara Osei
CommentAuthorInitials: AO
```
[Download full output](/metadata/python-net/_output_files/_index/quick-example/quick.txt)
{{< /tab >}}
{{< /tabs >}}

The same search finds the author of a PDF, the artist of a photo and the composer of an MP3: see [Find metadata properties]({{< ref "metadata/python-net/developer-guide/basic-usage/find-metadata-properties.md" >}}).

## Features

- **Read** — every property a file carries, or one metadata standard at a time: document properties, EXIF, IPTC, XMP, Image Resource Blocks, ID3v1, ID3v2, APEv2, Lyrics3, and the packages of each format.
- **Search** — find properties by name, value, or tag (person, time, content, legal...) with a Python predicate, across all formats at once.
- **Edit** — set, add, and update properties, or whole EXIF, IPTC, and XMP packages.
- **Remove** — remove the properties a predicate finds, or every property a file carries with one `sanitize()` call.
- **Inspect** — read a file's format, MIME type, page count, size, and encryption, and a document's comments, revisions, fields, attachments, and digital signatures.
- **Export** — save a file's metadata to XLSX, CSV, JSON, or XML.
- **Command line** — show, export, and remove metadata with the `groupdocs-metadata` command, without writing a script.

## Supported File Formats

GroupDocs.Metadata supports 110+ file formats across documents, spreadsheets, presentations, diagrams, images, audio, video, e-mail, e-books, fonts, CAD drawings, archives, and more. For the complete list see [Supported Document Formats]({{< ref "metadata/python-net/getting-started/supported-document-formats.md" >}}).

- **Microsoft Word** (DOC, DOCX, DOCM, DOT, DOTX, DOTM, ODT)
- **Microsoft Excel** (XLS, XLSX, XLSB, XLSM, XLT, XLTX, XLTM, ODS)
- **Microsoft PowerPoint** (PPT, PPTX, PPTM, PPS, PPSX, PPSM, POT, POTX, POTM)
- **Microsoft Visio** (VSD, VSDX, VSS, VSX, VTX, VDX)
- **Microsoft Project and OneNote** (MPP, MPT, ONE)
- **PDF** (PDF)
- **Images** (JPEG, PNG, GIF, BMP, TIFF, PSD, JPEG 2000, WebP, HEIC, HEIF, AVIF, DICOM, DjVu, EMF, WMF, SVG, CR2, DNG)
- **Audio** (MP3, WAV, OGG)
- **Video** (AVI, MOV, QT, MKV, MKA, MK3D, WEBM, FLV, ASF)
- **E-mail and contacts** (EML, MSG, VCF, VCR)
- **E-books** (EPUB, FB2, MOBI)
- **Fonts** (TTF, TTC, OTF, OTC)
- **CAD, GIS, and 3D** (DWG, DXF, GeoJSON, GML, GPX, KML, OSM, SHP, TopoJSON, 3DS, DAE, FBX, glTF, STL)
- **Archives and torrents** (ZIP, ZIPX, 7Z, RAR, TAR, GZ, BZ2, XZ, ZST, JAR, AAR, CB7, CBR, CBT, CBZ, TORRENT)

## Getting Started

- [System Requirements]({{< ref "metadata/python-net/getting-started/system-requirements.md" >}}) — supported platforms and Python versions.
- [Installation]({{< ref "metadata/python-net/getting-started/installation.md" >}}) — install the package from PyPI with `pip`.
- [Hello, World!]({{< ref "metadata/python-net/getting-started/hello-world.md" >}}) — read the properties of a Word document in a few lines of code.
- [Quick Start Guide]({{< ref "metadata/python-net/getting-started/quick-start-guide.md" >}}) — read, remove, and inspect metadata in under five minutes.
- [Command Line Interface]({{< ref "metadata/python-net/getting-started/command-line-interface.md" >}}) — show, export, and remove metadata from the terminal.

## Developer Guide

The [Developer Guide]({{< ref "metadata/python-net/developer-guide/_index.md" >}}) provides runnable code examples for every API feature: reading, searching, setting, adding, and removing properties, the EXIF, IPTC, and XMP standards, loading and saving files, and exporting metadata.

## AI Agents & LLM Integration

Using an AI coding assistant? The [AI Agents & LLM Integration]({{< ref "metadata/python-net/agents-and-llm-integration.md" >}}) page covers the bundled `AGENTS.md` reference, the GroupDocs MCP servers, and machine-readable documentation. [SDK, Cloud or MCP?]({{< ref "metadata/python-net/sdk-cloud-mcp.md" >}}) compares the ways to work with metadata from Python.

## Technical Support

If you experience any issues or have suggestions, visit the [Technical Support]({{< ref "metadata/python-net/technical-support.md" >}}) page. The [free support forum](https://forum.groupdocs.com/c/metadata) is also available for questions answered directly by the development team.
