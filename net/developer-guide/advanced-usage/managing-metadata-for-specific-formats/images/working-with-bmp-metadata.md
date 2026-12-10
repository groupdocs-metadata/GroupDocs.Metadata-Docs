---
id: working-with-bmp-metadata
url: metadata/net/working-with-bmp-metadata
title: Working with BMP metadata
weight: 2
description: ""
keywords: 
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
## Reading BMP header properties

The GroupDocs.Metadata API supports extracting format-specific information from BMP file headers.

The following are the steps to read the header of a BMP file.

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a BMP image
2.  Get the root metadata package
3.  Extract  the native metadata package using [BmpRootPackage.BmpHeader](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.image/bmprootpackage/properties/bmpheader)
4.  Read the BMP header properties


{{< tabs "bmp-read-header-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Image;
// ...

using (Metadata metadata = new Metadata("input.bmp"))
{
    var root = metadata.GetRootPackage<BmpRootPackage>();

    Console.WriteLine(root.BmpHeader.BitsPerPixel);
    Console.WriteLine(root.BmpHeader.ColorsImportant);
    Console.WriteLine(root.BmpHeader.HeaderSize);
    Console.WriteLine(root.BmpHeader.ImageSize);
    Console.WriteLine(root.BmpHeader.Planes);
}
```
{{< /tab >}}
{{< tab "input.bmp" >}}
{{< tab-text >}}
`input.bmp` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/images/working-with-bmp-metadata/input.bmp) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "bmp-read-header-properties.txt" >}}  
```text
24
0
40
240000
1
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/images/working-with-bmp-metadata/BmpReadHeaderProperties/bmp-read-header-properties.txt)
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