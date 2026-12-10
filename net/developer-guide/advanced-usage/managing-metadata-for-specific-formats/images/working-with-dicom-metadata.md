---
id: working-with-dicom-metadata
url: metadata/net/working-with-dicom-metadata
title: Working with DICOM metadata
weight: 3
description: ""
keywords: 
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
## Reading DICOM metadata properties

The GroupDocs.Metadata API supports extracting format-specific information from DICOM images.

The following are the steps to read the native DICOM metadata.

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a DICOM image
2.  Get the root metadata package
3.  Extract  the native metadata package using [DicomRootPackage.DicomPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.image/dicomrootpackage/properties/dicompackage)
4.  Read the DICOM metadata properties


{{< tabs "dicom-read-native-metadata-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Image;
// ...

using (Metadata metadata = new Metadata("input.dicom"))
{
    var root = metadata.GetRootPackage<DicomRootPackage>();
    if (root.DicomPackage != null)
    {
        Console.WriteLine(root.DicomPackage.BitsAllocated);
        Console.WriteLine(root.DicomPackage.HeaderOffset);
        Console.WriteLine(root.DicomPackage.NumberOfFrames);

        // ...
    }
}
```
{{< /tab >}}
{{< tab "input.dicom" >}}
{{< tab-text >}}
`input.dicom` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/images/working-with-dicom-metadata/input.dicom) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "dicom-read-native-metadata-properties.txt" >}}  
```text
16
1012
1
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/images/working-with-dicom-metadata/DicomReadNativeMetadataProperties/dicom-read-native-metadata-properties.txt)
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