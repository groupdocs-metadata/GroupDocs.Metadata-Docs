---
id: save-a-modified-file-to-a-specified-location
url: metadata/net/save-a-modified-file-to-a-specified-location
title: Save a modified file to a specified location
weight: 2
description: "This article shows how to save a document to a specified location on a local disk"
keywords: save a document to a specified location
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
This example shows how to save a document to a specified location on a local disk.


{{< tabs "save-file-to-specified-location" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Metadata;
// ...

using (Metadata metadata = new Metadata("input.jpg"))
{
    // Edit or remove metadata here
    // ...

    metadata.Save("./output.jpg");
}
```
{{< /tab >}}
{{< tab "input.jpg" >}}
{{< tab-text >}}
`input.jpg` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/saving-files/save-a-modified-file-to-a-specified-location/input.jpg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.jpg" >}}  
```text
Binary file (JPG, 62 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/saving-files/save-a-modified-file-to-a-specified-location/SaveFileToSpecifiedLocation/output.jpg)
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