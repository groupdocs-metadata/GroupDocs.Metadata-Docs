---
id: hello-world
url: metadata/python-net/hello-world
title: Hello, World!
second_title: Basic Example of Using GroupDocs.Metadata for Python via .NET
linkTitle: Hello World
weight: 2
keywords: "hello world, example, get started, read metadata, document properties, GroupDocs.Metadata, python"
description: Quickly get started with GroupDocs.Metadata for Python via .NET by reading the title, author, company and creation date of a Word document.
productName: GroupDocs.Metadata for Python via .NET
hideChildren: False
toc: True
---

## Introduction
A "Hello, World!" example is often the first step when exploring GroupDocs.Metadata for Python via .NET. It serves as a simple test to confirm that your development environment is correctly set up and that the library is functioning as expected.

## Overview
GroupDocs.Metadata for Python via .NET reads, edits and removes the metadata of documents, images, audio, video and other files: document properties, EXIF, IPTC and XMP, ID3 tags and more. A wide range of [supported formats]({{< ref "metadata/python-net/getting-started/supported-document-formats.md" >}}) makes it versatile for different use cases.

## How to read the properties of a document
The following steps demonstrate how to read the built-in properties of a Word document using GroupDocs.Metadata for Python via .NET:

1. Import the `Metadata` class from `groupdocs.metadata`.
2. Open a `Metadata` with the path to the document.
3. Get the document's root package with `get_root_package()`.
4. Read the properties from its `document_properties`.

## Complete example
The example below prints the title, author, company and creation date of a Word document:

{{< tabs "hello-world" >}}
{{< tab "hello_world.py" >}}
```python
from groupdocs.metadata import Metadata


def hello_world():
    # Open the document; the context manager closes it when the block ends
    with Metadata("./input.docx") as metadata:
        # The root package of a Word document holds its built-in properties
        properties = metadata.get_root_package().document_properties
        print(f"Title: {properties.title}")
        print(f"Author: {properties.author}")
        print(f"Company: {properties.company}")
        print(f"Created: {properties.created_time}")


if __name__ == "__main__":
    hello_world()
```
{{< /tab >}}
{{< tab "input.docx" >}}
{{< tab-text >}}
`input.docx` is the sample file used in this example. Click [here](/metadata/python-net/_sample_files/getting-started/hello-world/input.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "hello-world.txt" >}}  
```text
Title: Supply agreement 2027
Author: Lena Park
Company: Harbor Lane Provisions
Created: 2026-11-25 10:00:00+00:00
```
[Download full output](/metadata/python-net/_output_files/getting-started/hello-world/hello_world/hello-world.txt)
{{< /tab >}}
{{< /tabs >}}

Each format has a root package of its own: a spreadsheet's or a presentation's has `document_properties` too, a JPEG's has `exif_package`, `iptc_package` and `xmp_package`, and an MP3's has `id3v1` and `id3v2`. To read the properties of any file without knowing its format, search them with `find_properties()`: see [Find metadata properties]({{< ref "metadata/python-net/developer-guide/basic-usage/find-metadata-properties.md" >}}).

Without a license, GroupDocs.Metadata runs in evaluation mode and reads only the first few properties of each package: see [Licensing and Evaluation]({{< ref "metadata/python-net/getting-started/licensing-and-subscription.md" >}}).

## Additional resources
This demo references the GroupDocs.Metadata for Python via .NET [code samples](https://github.com/groupdocs-metadata/GroupDocs.Metadata-for-Python-via-.NET/).
