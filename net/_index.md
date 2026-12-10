---
id: home
url: metadata/net
title: GroupDocs.Metadata for .NET
weight: 1
description: "GroupDocs.Metadata for .NET reads, edits, and removes the metadata of documents, images, audio, video, and other files in 110+ formats: document properties, EXIF, IPTC, XMP, ID3 tags, and more. No Microsoft Office or other third-party software is needed."
keywords: GroupDocs.Metadata, .NET, C#, metadata, read metadata, edit metadata, remove metadata, sanitize, EXIF, IPTC, XMP, ID3, document properties, PDF, DOCX, XLSX, PPTX, JPEG, MP3
productName: GroupDocs.Metadata for .NET
hideChildren: True
toc: True
structuredData:
    showOrganization: True
---
<img src="/logo/128x128/groupdocs-metadata-net.png" alt="groupdocs-metadata-net-home" align="left" style="width:110px; margin: 0 30px 30px 0"/>

<img src="https://img.shields.io/nuget/v/groupdocs.metadata?label=GroupDocs.Metadata%20for%20.NET%20NuGet" alt="NuGet package">
<img src="https://img.shields.io/nuget/dt/GroupDocs.Metadata?label=nuget%20downloads" alt="NuGet downloads">

{{< button style="primary" link="https://releases.groupdocs.com/metadata/net/release-notes/" >}} <svg class="gdoc-icon gdoc-product-doc__btn-icon"><use xlink:href="/img/groupdocs-stack.svg#document"></use></svg> Release notes {{< /button >}}
{{< button style="primary" link="https://releases.groupdocs.com/metadata/net/" >}} {{< icon "gdoc_download" >}} Download ZIP or MSI {{< /button >}}
{{< button style="primary" link="https://www.nuget.org/packages/GroupDocs.Metadata" >}} {{< icon "gdoc_download" >}} Download from NuGet {{< /button >}}
{{< button style="primary" link="https://products.groupdocs.app/metadata/total" >}} <svg class="gdoc-icon gdoc-product-doc__btn-icon"><use xlink:href="/img/groupdocs-stack.svg#app"></use></svg> Online app {{< /button >}}

[GroupDocs.Metadata for .NET](https://products.groupdocs.com/metadata/net/) is a **.NET metadata management API for C#** that **reads, edits, and removes the metadata** of documents, images, audio, video, and other files: document properties, EXIF, IPTC, and XMP, ID3 tags, and the hidden details a file keeps about the people who made it. It works the same way in **110+ file formats**, such as **DOCX, XLSX, PPTX, PDF, JPEG, PNG, MP3, AVI, EML, and ZIP**, without Microsoft Office, Adobe Acrobat, or any other third-party application.

<div style="clear:left"></div>

## Quick example

The following C# example lists the properties of a Word document that name a person: its author, last editor, manager, and the authors of its comments.

{{< tabs "quick-example">}}
{{< tab "C#" >}}
```csharp
using System;
using System.Linq;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Tagging;
// ...

// Find every property tagged as naming a person
using (Metadata metadata = new Metadata("input.docx"))
{
    var properties = metadata.FindProperties(p => p.Tags.Any(t => t.Category == Tags.Person));
    foreach (var property in properties)
    {
        Console.WriteLine("{0}: {1}", property.Name, property.Value);
    }
}
```
{{< /tab >}}
{{< tab "input.docx" >}}
{{< tab-text >}}
`input.docx` is the sample file used in this example. Click [here](/metadata/net/_sample_files/input.docx) to download it.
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
[Download full output](/metadata/net/_output_files/_index/QuickExample/quick.txt)
{{< /tab >}}
{{< /tabs >}}

## Features

- **110+ Supported File Formats**: Work with the metadata of Microsoft Office, PDF, image, audio, video, e-mail, e-book, font, CAD, and archive files through one API.
- **Read**: Every property a file carries, or one metadata standard at a time: document properties, EXIF, IPTC, XMP, Image Resource Blocks, ID3v1, ID3v2, APEv2, Lyrics3, and the packages of each format.
- **Search**: Find properties by name, value, or tag (person, time, content, legal...) with a predicate, across all formats at once.
- **Edit**: Set, add, and update properties, or whole EXIF, IPTC, and XMP packages.
- **Remove**: Remove the properties a predicate finds, or every property a file carries with one `Sanitize()` call.
- **Inspect**: Read a file's format, MIME type, page count, size, and encryption, and a document's comments, revisions, fields, attachments, and digital signatures.
- **Export and preview**: Save a file's metadata to XLS(X), CSV, JSON, or XML, and render document pages to images.
- **Windows, Linux, and macOS**: One NuGet package for .NET Framework 4.7.2 and later and .NET 6 and later.

## Supported File Formats

GroupDocs.Metadata supports 110+ file formats across documents, spreadsheets, presentations, diagrams, images, audio, video, e-mail, e-books, fonts, CAD drawings, archives, and more. See the [full list of supported formats]({{< ref "metadata/net/getting-started/supported-document-formats.md" >}}).

- **Microsoft Word**: DOC, DOCX, DOCM, DOT, DOTX, DOTM, ODT
- **Microsoft Excel**: XLS, XLSX, XLSB, XLSM, XLT, XLTX, XLTM, ODS
- **Microsoft PowerPoint**: PPT, PPTX, PPTM, PPS, PPSX, PPSM, POT, POTX, POTM
- **Microsoft Visio**: VSD, VSDX, VSS, VSX, VTX, VDX
- **Microsoft Project and OneNote**: MPP, MPT, ONE
- **PDF**: PDF
- **Images**: JPEG, PNG, GIF, BMP, TIFF, PSD, JPEG 2000, WebP, HEIC, HEIF, AVIF, DICOM, DjVu, EMF, WMF, SVG, CR2, DNG
- **Audio**: MP3, WAV, OGG
- **Video**: AVI, MOV, QT, MKV, MKA, MK3D, WEBM, FLV, ASF
- **E-mail and contacts**: EML, MSG, VCF, VCR
- **E-books**: EPUB, FB2, MOBI
- **Fonts**: TTF, TTC, OTF, OTC
- **CAD, GIS, and 3D**: DWG, DXF, GeoJSON, GML, GPX, KML, OSM, SHP, TopoJSON, 3DS, DAE, FBX, glTF, STL
- **Archives and torrents**: ZIP, ZIPX, 7Z, RAR, TAR, GZ, BZ2, XZ, ZST, JAR, AAR, CB7, CBR, CBT, CBZ, TORRENT

## Getting Started

To start working with metadata in a .NET application, check the [System Requirements]({{< ref "metadata/net/getting-started/system-requirements.md" >}}), [install GroupDocs.Metadata]({{< ref "metadata/net/getting-started/installation.md" >}}), and review the [Features Overview]({{< ref "metadata/net/getting-started/features-overview.md" >}}), the [Supported File Formats]({{< ref "metadata/net/getting-started/supported-document-formats.md" >}}), and [How to Run Examples]({{< ref "metadata/net/getting-started/how-to-run-examples.md" >}}). Without a license, GroupDocs.Metadata works in evaluation mode, whose limits [Evaluation Limitations and Licensing]({{< ref "metadata/net/getting-started/evaluation-limitations-and-licensing.md" >}}) describes.

## Developer Guide

The [Developer Guide]({{< ref "metadata/net/developer-guide/_index.md" >}}) provides practical C# examples for working with GroupDocs.Metadata for .NET. Learn how to [get document information]({{< ref "metadata/net/developer-guide/basic-usage/get-document-info.md" >}}), [find]({{< ref "metadata/net/developer-guide/basic-usage/find-metadata-properties.md" >}}), [set]({{< ref "metadata/net/developer-guide/basic-usage/set-metadata-properties.md" >}}), and [remove]({{< ref "metadata/net/developer-guide/basic-usage/remove-metadata-properties.md" >}}) properties, [clean a file of all its metadata]({{< ref "metadata/net/developer-guide/basic-usage/clean-metadata.md" >}}), work with the [EXIF, IPTC, and XMP standards]({{< ref "metadata/net/developer-guide/advanced-usage/working-with-metadata-standards/_index.md" >}}), and [manage the metadata of specific formats]({{< ref "metadata/net/developer-guide/advanced-usage/managing-metadata-for-specific-formats/_index.md" >}}). The [Use Cases]({{< ref "metadata/net/use-cases/_index.md" >}}) show complete tasks, the [API Reference](https://reference.groupdocs.com/metadata/net/) documents every class and member, and the [GroupDocs.Metadata for .NET examples](https://github.com/groupdocs-metadata/GroupDocs.Metadata-for-.NET) repository holds runnable projects.

## Technical Support

If you encounter an issue while using GroupDocs.Metadata for .NET or have a question about working with metadata, post it on the [free support forum](https://forum.groupdocs.com/c/metadata), where the development team answers directly. Paid support is available through the [helpdesk](https://helpdesk.groupdocs.com/).
