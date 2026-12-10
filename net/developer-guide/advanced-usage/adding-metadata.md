---
id: adding-metadata
url: metadata/net/adding-metadata
title: Adding metadata
weight: 5
description: "This article shows how to add metadata properties which is the most sophisticated feature of the GroupDocs.Metadata search engine"
keywords: Adding metadata, Adding metadata properties
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
Adding metadata properties is the most sophisticated feature of the GroupDocs.Metadata search engine. When you call the [AddProperties](https://reference.groupdocs.com/net/metadata/groupdocs.metadata/metadata/methods/addproperties) method it examines all available metadata packages and tries to pick up a known property that would satisfy the specified predicate. Note that the property will be added to metadata packages that fit the following criteria: 

1.  Only existing metadata packages will be affected. No new packages are added during this operation
2.  There should be a known metadata property in the package structure that fits the search condition but is actually missing in the package. All properties supported by a certain package are usually defined in the specification of a particular metadata standard


{{< tabs "adding-metadata" >}}
{{< tab "C#" >}}
```csharp
using System;
using System.Linq;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Common;
using GroupDocs.Metadata.Tagging;
// ...

using (Metadata metadata = new Metadata("input.docx"))
{
    // Add a property containing the file last printing date
    var affected = metadata.AddProperties(p => p.Tags.Contains(Tags.Time.Printed), new PropertyValue(DateTime.Now));
    Console.WriteLine("Affected properties: {0}", affected);

    metadata.Save("./output.docx");
}
```
{{< /tab >}}
{{< tab "input.docx" >}}
{{< tab-text >}}
`input.docx` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/adding-metadata/input.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.docx" >}}  
```text
Binary file (DOCX, 10 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/adding-metadata/AddingMetadata/output.docx)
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