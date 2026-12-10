---
id: save-a-modified-file-to-a-stream
url: metadata/net/save-a-modified-file-to-a-stream
title: Save a modified file to a stream
weight: 3
description: "This article shows how to save a file to the specified stream"
keywords: save a file to the specified stream
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
This example shows how to save a file to the specified stream.


{{< tabs "save-file-to-specified-stream" >}}
{{< tab "C#" >}}
```csharp
using System.IO;
using GroupDocs.Metadata;
// ...

using (MemoryStream stream = new MemoryStream())
{
    using (Metadata metadata = new Metadata("input.png"))
    {
        // Edit or remove metadata here
        // ...

        metadata.Save(stream);
    }
}
```
{{< /tab >}}
{{< tab "input.png" >}}
{{< tab-text >}}
`input.png` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/saving-files/save-a-modified-file-to-a-stream/input.png) to download it.
{{< /tab-text >}}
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