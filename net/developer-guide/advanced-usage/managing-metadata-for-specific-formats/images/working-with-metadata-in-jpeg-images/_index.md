---
id: working-with-metadata-in-jpeg-images
url: metadata/net/working-with-metadata-in-jpeg-images
title: Working with metadata in JPEG images
weight: 6
description: ""
keywords: 
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
## Reading Photoshop metadata properties

The GroupDocs Metadata API allows the user to read Adobe Photoshop metadata associated with a JPEG image. For more information on the Photoshop file format and metadata blocks that can be attached to images of different formats please refer to the specification: [https://www.adobe.com/devnet-apps/photoshop/fileformatashtml/](https://www.adobe.com/devnet-apps/photoshop/fileformatashtml/).

The code sample below demonstrates how to extract image resource blocks (building blocks of the Photoshop file format) from a JPEG image.

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a JPEG image
2.  Get the root metadata package
3.  Extract the [ImageResourcePackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.image/imageresourcepackage) instance and obtain a list of [ImageResourceBlock](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.image/imageresourceblock) objects
4.  Iterate trough the collection of resource blocks


{{< tabs "jpeg-read-image-resource-blocks" >}}
{{< tab "C#" >}}
```csharp
using System;
using System.Linq;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Image;
// ...

using (Metadata metadata = new Metadata("irb.jpg"))
{
    var root = metadata.GetRootPackage<JpegRootPackage>();

    if (root.ImageResourcePackage != null)
    {
        foreach (var block in root.ImageResourcePackage.ToList())
        {
            Console.WriteLine(block.Signature);
            Console.WriteLine(block.ID);
            Console.WriteLine(block.Name);
            Console.WriteLine("{0} bytes", block.Data.Length);
        }
    }
}
```
{{< /tab >}}
{{< tab "irb.jpg" >}}
{{< tab-text >}}
`irb.jpg` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/images/working-with-metadata-in-jpeg-images/irb.jpg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "jpeg-read-image-resource-blocks.txt" >}}  
```text
8BIM
ResolutionInfo

16 bytes
8BIM
Iptc

541 bytes
8BIM
CaptionDigestPhotoshop7
[TRUNCATED]
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/images/working-with-metadata-in-jpeg-images/_index/JpegReadImageResourceBlocks/jpeg-read-image-resource-blocks.txt)
{{< /tab >}}
{{< /tabs >}}

## Removing Photoshop metadata properties

GroupDocs.Metadata for .NET also supports removing Photoshop metadata blocks from a JPEG image. Please see the code sample below that demonstrates how to remove the whole Photoshop metadata package from a JPEG image.


{{< tabs "jpeg-remove-image-resource-blocks" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Image;
// ...

using (Metadata metadata = new Metadata("irb.jpg"))
{
    var root = metadata.GetRootPackage<JpegRootPackage>();

    root.RemoveImageResourcePackage();

    metadata.Save("./output.jpg");
}
```
{{< /tab >}}
{{< tab "irb.jpg" >}}
{{< tab-text >}}
`irb.jpg` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/images/working-with-metadata-in-jpeg-images/irb.jpg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.jpg" >}}  
```text
Binary file (JPG, 47 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/images/working-with-metadata-in-jpeg-images/_index/JpegRemoveImageResourceBlocks/output.jpg)
{{< /tab >}}
{{< /tabs >}}

## Detecting barcodes in a JPEG image

This feature allows you to detect barcodes of different types in a JPEG image. The following code snippet detects all barcodes in a JPEG and return their types.


{{< tabs "jpeg-detect-barcodes" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Image;
// ...

using (Metadata metadata = new Metadata("barcode.jpg"))
{
    var root = metadata.GetRootPackage<JpegRootPackage>();

    var barcodeTypes = root.DetectBarcodeTypes();
    foreach (var barcodeType in barcodeTypes)
    {
        Console.WriteLine(barcodeType);
    }
}
```
{{< /tab >}}
{{< tab "barcode.jpg" >}}
{{< tab-text >}}
`barcode.jpg` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/images/working-with-metadata-in-jpeg-images/barcode.jpg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "jpeg-detect-barcodes.txt" >}}  
```text
Code128
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/images/working-with-metadata-in-jpeg-images/_index/JpegDetectBarcodes/jpeg-detect-barcodes.txt)
{{< /tab >}}
{{< /tabs >}}

## Extracting MakerNote metadata

The GroupDocs.Metadata API allows users to read MakerNote properties stored by various camera manufacturers. Please visit the following documentation section for more information: [Extracting MakerNote metadata]({{< ref "metadata/net/developer-guide/advanced-usage/managing-metadata-for-specific-formats/images/working-with-metadata-in-jpeg-images/extracting-makernote-metadata.md" >}})

## Working with XMP metadata

GroupDocs.Metadata for .NET allows managing XMP metadata in JPEG images. For more details please refer to the following guide: [Working with XMP metadata]({{< ref "metadata/net/developer-guide/advanced-usage/working-with-metadata-standards/working-with-xmp-metadata.md" >}}).

## Working with EXIF metadata

The GroupDocs.Metadata API supports handling EXIF metadata in JPEG images. Please find appropriate code samples in the [Working with EXIF metadata]({{< ref "metadata/net/developer-guide/advanced-usage/working-with-metadata-standards/working-with-exif-metadata.md" >}}) section.

## Working with IPTC metadata

GroupDocs.Metadata for .NET is also able to work with IPTC metadata in JPEG images. Please find more information in the [Working with IPTC IIM metadata]({{< ref "metadata/net/developer-guide/advanced-usage/working-with-metadata-standards/working-with-iptc-iim-metadata.md" >}}) section.

## More resources

### GitHub examples

You may easily run the code above and see the feature in action in our GitHub examples:

*   [GroupDocs.Metadata for .NET examples](https://github.com/groupdocs-metadata/GroupDocs.Metadata-for-.NET)
    
*   [GroupDocs.Metadata for Java examples](https://github.com/groupdocs-metadata/GroupDocs.Metadata-for-Java)
    

### JPEG metadata management demo App
The [JPG Metadata Editing](https://products.groupdocs.app/metadata/jpg) app is available to view and edit metadata of JPEG images, including EXIF, XMP, IPTC, camera settings, GPS location, and other properties.
