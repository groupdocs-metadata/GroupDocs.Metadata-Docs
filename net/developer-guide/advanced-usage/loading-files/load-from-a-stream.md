---
id: load-from-a-stream
url: metadata/net/load-from-a-stream
title: Load from a stream
weight: 2
description: "This example demonstrates how to load a file from a stream."
keywords: load a file from a stream
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
This example demonstrates how to load a file from a stream.


{{< tabs "load-from-stream" >}}
{{< tab "C#" >}}
```csharp
using System.IO;
using GroupDocs.Metadata;
// ...

using (Stream stream = File.Open("input.doc", FileMode.Open, FileAccess.ReadWrite))
using (Metadata metadata = new Metadata(stream))
{
    // Extract, edit or remove metadata here
}
```
{{< /tab >}}
{{< tab "input.doc" >}}
{{< tab-text >}}
`input.doc` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/loading-files/load-from-a-stream/input.doc) to download it.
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