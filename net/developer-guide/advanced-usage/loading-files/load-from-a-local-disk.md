---
id: load-from-a-local-disk
url: metadata/net/load-from-a-local-disk
title: Load from a local disk
weight: 1
description: "The following example demonstrates how to load file from local disk."
keywords: load file from local disk
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
The following example demonstrates how to load a file from a local disk.


{{< tabs "load-from-local-disk" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Common;
// ...

// Absolute or relative path to your document
string inputPath = "input.docx";
using (Metadata metadata = new Metadata(inputPath))
{
    // Extract, edit or remove metadata here
    IDocumentInfo info = metadata.GetDocumentInfo();
    Console.WriteLine("Loaded {0} ({1} bytes)", info.FileType.FileFormat, info.Size);
}
```
{{< /tab >}}
{{< tab "input.docx" >}}
{{< tab-text >}}
`input.docx` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/loading-files/load-from-a-local-disk/input.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "load-from-local-disk.txt" >}}  
```text
Loaded WordProcessing (10311 bytes)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/loading-files/load-from-a-local-disk/LoadFromLocalDisk/load-from-local-disk.txt)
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
