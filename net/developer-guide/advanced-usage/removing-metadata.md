---
id: removing-metadata
url: metadata/net/removing-metadata
title: Removing metadata
weight: 3
description: "Example demonstrates some advanced usage scenarios of the GroupDocs.Metadata search engine allowing to remove metadata properties"
keywords: remove metadata, remove metadata properties
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
Not all metadata properties extracted from a file are marked with tags. Some file formats and metadata standards allow adding fully custom properties that can't be properly tagged by the library since their purpose is not clearly defined in the appropriate format/standard specification. In such cases, you can use the name of the property to locate and remove it. The following example demonstrates some advanced usage scenarios of the GroupDocs.Metadata search engine allowing to remove metadata properties.

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a file to be modified
2.  Pass a search predicate to the [RemoveProperties](https://reference.groupdocs.com/net/metadata/groupdocs.metadata/metadata/methods/removeproperties) method.
3.  Check the number of properties that were actually removed
4.  [Save]({{< ref "metadata/net/developer-guide/advanced-usage/saving-files/_index.md" >}}) the changes


{{< tabs "removing-metadata" >}}
{{< tab "C#" >}}
```csharp
using System;
using System.Linq;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Tagging;
// ...

using (Metadata metadata = new Metadata("input.docx"))
{
    // Remove all mentions of any people contributed in file creation
    // Remove all properties with the specified name
    var affected = metadata.RemoveProperties(p => p.Tags.Any(t => t.Category == Tags.Person) || p.Name == "CustomProperty");

    Console.WriteLine("Affected properties: {0}", affected);

    metadata.Save("./output.docx");
}
```
{{< /tab >}}
{{< tab "input.docx" >}}
{{< tab-text >}}
`input.docx` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/removing-metadata/input.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.docx" >}}  
```text
Binary file (DOCX, 10 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/removing-metadata/RemovingMetadata/output.docx)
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