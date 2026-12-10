---
id: working-with-metadata-in-note-formats
url: metadata/net/working-with-metadata-in-note-formats
title: Working with metadata in Note formats
weight: 7
description: ""
keywords: 
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
GroupDocs.Metadata for .NET provides functionality that allows working with ONE files created by different versions of Microsoft OneNote. Please see the code samples below for more information.

## Inspecting Note documents

The inspection feature that is introduced in this section doesn't work with metadata directly but extracts some useful pieces of information that can be considered as metadata under some circumstances. For example, you may want to obtain information about pages in a note document. Please follow the example below to learn how to do that.

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a Note document
2.  Extract the root metadata package
3.  Use the [InspectionPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.document/noterootpackage/properties/inspectionpackage) property to inspect the document


{{< tabs "note-read-inspection-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Document;
// ...

using (Metadata metadata = new Metadata("input.one"))
{
    var root = metadata.GetRootPackage<NoteRootPackage>();

    if (root.InspectionPackage.Pages != null)
    {
        foreach (var page in root.InspectionPackage.Pages)
        {
            Console.WriteLine(page.Title);
            Console.WriteLine(page.Author);
            Console.WriteLine(page.CreationTime);
            Console.WriteLine(page.LastModificationTime);
        }
    }
}
```
{{< /tab >}}
{{< tab "input.one" >}}
{{< tab-text >}}
`input.one` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-note-formats/input.one) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "note-read-inspection-properties.txt" >}}  
```text
Snag list
Ruth Okafor
11/27/2026 9:00:00 AM
11/27/2026 3:00:00 PM
Deliveries
Ruth Okafor
11/30/2026 7:30:00 AM
11/30/2026 1:30:00 PM
Opening-day handover
Ruth Okafor
[TRUNCATED]
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-note-formats/NoteReadInspectionProperties/note-read-inspection-properties.txt)
{{< /tab >}}
{{< /tabs >}}

## Reading document statistics

Most office applications are able to display simple text statistics for loaded documents. It can be an estimated word count, page count, character count, etc. The GroupDocs.Metadata API provides similar functionality for some document formats. The following code sample demonstrates how to obtain the text statistics for a Note document.


{{< tabs "note-read-document-statistics" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Document;
// ...

using (Metadata metadata = new Metadata("input.one"))
{
    var root = metadata.GetRootPackage<NoteRootPackage>();
    Console.WriteLine(root.DocumentStatistics.CharacterCount);
    Console.WriteLine(root.DocumentStatistics.PageCount);
    Console.WriteLine(root.DocumentStatistics.WordCount);
}
```
{{< /tab >}}
{{< tab "input.one" >}}
{{< tab-text >}}
`input.one` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-note-formats/input.one) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "note-read-document-statistics.txt" >}}  
```text
520
3
96
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-note-formats/NoteReadDocumentStatistics/note-read-document-statistics.txt)
{{< /tab >}}
{{< /tabs >}}

## More resources
### GitHub examples
You may easily run the code above and see the feature in action in our GitHub examples:
*   [GroupDocs.Metadata for .NET examples](https://github.com/groupdocs-metadata/GroupDocs.Metadata-for-.NET)    
*   [GroupDocs.Metadata for Java examples](https://github.com/groupdocs-metadata/GroupDocs.Metadata-for-Java)    

### Free online document metadata management App
Along with full featured .NET library we provide simple, but powerful free Apps.
You are welcome to view and edit metadata of PDF, DOC, DOCX, PPT, PPTX, XLS, XLSX, emails, images and more with our free online [Free Online Document Metadata Viewing and Editing App](https://products.groupdocs.app/metadata).