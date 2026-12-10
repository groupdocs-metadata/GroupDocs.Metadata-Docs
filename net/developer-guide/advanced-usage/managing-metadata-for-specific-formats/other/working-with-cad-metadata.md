---
id: working-with-cad-metadata
url: metadata/net/working-with-cad-metadata
title: Working with CAD metadata
weight: 2
description: ""
keywords: 
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
The GroupDocs Metadata API provides the feature to read basic metadata in CAD files. The supported CAD formats are:

*   DWG
*   DXF

## Reading CAD metadata

To access metadata in a CAD drawing, the GroupDocs.Metadata API provides the [CadRootPackage.CadPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.cad/cadrootpackage/properties/cadpackage) property.

The following code snippet reads metadata associated with a CAD file.


{{< tabs "cad-read-native-metadata-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Cad;
// ...

using (Metadata metadata = new Metadata("input.dxf"))
{
    var root = metadata.GetRootPackage<CadRootPackage>();

    Console.WriteLine(root.CadPackage.AcadVersion);
    Console.WriteLine(root.CadPackage.Author);
    Console.WriteLine(root.CadPackage.Comments);
    Console.WriteLine(root.CadPackage.CreatedDateTime);
    Console.WriteLine(root.CadPackage.HyperlinkBase);
    Console.WriteLine(root.CadPackage.Keywords);
    Console.WriteLine(root.CadPackage.LastSavedBy);
    Console.WriteLine(root.CadPackage.Title);

    // ...
}
```
{{< /tab >}}
{{< tab "input.dxf" >}}
{{< tab-text >}}
`input.dxf` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/other/working-with-cad-metadata/input.dxf) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "cad-read-native-metadata-properties.txt" >}}  
```text
Ac1027


9/10/2026 8:00:00 AM
https://www.harborlane.example/sites/north-pier/

Jonas Weber
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/other/working-with-cad-metadata/CadReadNativeMetadataProperties/cad-read-native-metadata-properties.txt)
{{< /tab >}}
{{< /tabs >}}

## Updating DXF metadata

The GroupDocs.Metadata API also allows updating metadata properties in a DXF drawing. Please check the code sample below.

{{< tabs "cad-update-dxf-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Common;
using GroupDocs.Metadata.Formats.Cad;
// ...

using (Metadata metadata = new Metadata("input.dxf"))
{
    var root = metadata.GetRootPackage<CadRootPackage>();

    root.CadPackage.SetProperties(p => p.Name == "Author", new PropertyValue("GroupDocs"));
    root.CadPackage.SetProperties(p => p.Name == "Comments", new PropertyValue("test comment"));
    root.CadPackage.SetProperties(p => p.Name == "HyperlinkBase", new PropertyValue("test hyperlink base"));
    root.CadPackage.SetProperties(p => p.Name == "Keywords", new PropertyValue("test keywords"));
    root.CadPackage.SetProperties(p => p.Name == "LastSavedBy", new PropertyValue("test editor"));
    root.CadPackage.SetProperties(p => p.Name == "RevisionNumber", new PropertyValue("test revision number"));
    root.CadPackage.SetProperties(p => p.Name == "Subject", new PropertyValue("test subject"));
    root.CadPackage.SetProperties(p => p.Name == "Title", new PropertyValue("test title"));
    root.CadPackage.SetProperties(p => p.Name == "CreatedDateTime", new PropertyValue(DateTime.Now.AddDays(-1)));
    root.CadPackage.SetProperties(p => p.Name == "ModifiedDateTime", new PropertyValue(DateTime.Now));

    metadata.Save("./output.dxf");
}
```
{{< /tab >}}
{{< tab "input.dxf" >}}
{{< tab-text >}}
`input.dxf` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/other/working-with-cad-metadata/input.dxf) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.dxf" >}}  
```text
Binary file (DXF, 10 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/other/working-with-cad-metadata/CadUpdateDxfProperties/output.dxf)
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