---
id: save-a-modified-file-to-the-original-source
url: metadata/net/save-a-modified-file-to-the-original-source
title: Save a modified file to the original source
weight: 1
description: "This article shows how to save the modified content to the underlying source."
keywords: how to save the modified content to the underlying source
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
This example shows how to save the modified content to the underlying source.


{{< tabs "save-file-to-original-source" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
// ...

using (Metadata metadata = new Metadata("input.ppt"))
{
    // Edit or remove metadata here
    int removed = metadata.Sanitize();
    Console.WriteLine("Removed {0} properties", removed);

    // Saves the document to the underlying source (stream or file)
    metadata.Save();
}
```
{{< /tab >}}
{{< tab "input.ppt" >}}
{{< tab-text >}}
`input.ppt` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/saving-files/save-a-modified-file-to-the-original-source/input.ppt) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "input.ppt" >}}  
```text
Binary file (PPT, 166 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/saving-files/save-a-modified-file-to-the-original-source/SaveFileToOriginalSource/input.ppt)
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