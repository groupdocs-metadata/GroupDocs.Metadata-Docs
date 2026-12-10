---
id: exporting-metadata-properties
url: metadata/net/exporting-metadata-properties
title: Exporting metadata properties
weight: 1
description: "This article provides the knowledge that how to export metadata properties to an Excel workbook."
keywords: export metadata properties, export metadata properties to an Excel workbook  
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
This example demonstrates how to export metadata properties to an Excel workbook. For more information please refer to the [ExportManager](https://reference.groupdocs.com/metadata/net/groupdocs.metadata.export/exportmanager) class.


{{< tabs "exporting-metadata-properties" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Metadata;
using GroupDocs.Metadata.Common;
using GroupDocs.Metadata.Export;
// ...

using (Metadata metadata = new Metadata("input.pdf"))
{
    RootMetadataPackage root = metadata.GetRootPackage();
    if (root != null)
    {
        // Initialize the export manager with the root metadata package to export the whole metadata tree
        ExportManager manager = new ExportManager(root);
        manager.Export("./export.xls", ExportFormat.Xls);
    }
}
```
{{< /tab >}}
{{< tab "input.pdf" >}}
{{< tab-text >}}
`input.pdf` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/working-with-metadata-properties/exporting-metadata-properties/input.pdf) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "export.xls" >}}  
```text
Binary file (XLS, 9 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/working-with-metadata-properties/exporting-metadata-properties/ExportingMetadataProperties/export.xls)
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