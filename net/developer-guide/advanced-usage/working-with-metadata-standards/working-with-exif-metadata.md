---
id: working-with-exif-metadata
url: metadata/net/working-with-exif-metadata
title: Working with EXIF metadata
weight: 1
description: "This article explains how to access EXIF metadata in a file of any supported format."
keywords: EXIF metadata
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
## What is EXIF?

According to the [specification](https://www.exif.org/Exif2-2.PDF), EXIF (Exchangeable image file format) is a standard that specifies the formats to be used for images, sound and tags in digital still cameras and in other systems handling the image and sound files recorded by digital still cameras. Despite the confusing definition and name of the format, EXIF is just a metadata standard. In fact, it simply defines a way to store metadata properties in a variety of well-known image and audio formats. The EXIF tag structure is borrowed from TIFF files. The [specification](https://www.exif.org/Exif2-2.PDF) declares a set of tags intended to store technical details such as the geolocation of the place where a picture was taken, the name of the camera owner, camera settings, etc. 

{{< alert style="info" >}}
Please refer to the [following article](https://en.wikipedia.org/wiki/Exif) to get more information on the standard.
{{< /alert >}}

## Reading basic EXIF properties

To access EXIF metadata in a file of any supported format, GroupDocs.Metadata provides the [IExif.ExifPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.exif/iexif/properties/exifpackage) property. The following are the steps to read EXIF metadata:

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a file that contains EXIF metadata
2.  Extract the EXIF metadata package using the [IExif.ExifPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.exif/iexif/properties/exifpackage) property

The following code snippet gets EXIF properties of a TIFF image and displays them on the screen. 


{{< tabs "read-basic-exif-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Standards.Exif;
// ...

using (Metadata metadata = new Metadata("exif.tiff"))
{
    IExif root = metadata.GetRootPackage() as IExif;
    if (root != null && root.ExifPackage != null)
    {
        Console.WriteLine(root.ExifPackage.Artist);
        Console.WriteLine(root.ExifPackage.Copyright);
        Console.WriteLine(root.ExifPackage.ImageDescription);
        Console.WriteLine(root.ExifPackage.Make);
        Console.WriteLine(root.ExifPackage.Model);
        Console.WriteLine(root.ExifPackage.Software);
        Console.WriteLine(root.ExifPackage.ImageWidth);
        Console.WriteLine(root.ExifPackage.ImageLength);

        // ...

        Console.WriteLine(root.ExifPackage.ExifIfdPackage.BodySerialNumber);
        Console.WriteLine(root.ExifPackage.ExifIfdPackage.CameraOwnerName);
        Console.WriteLine(root.ExifPackage.ExifIfdPackage.UserComment);

        // ...

        Console.WriteLine(root.ExifPackage.GpsPackage.Altitude);
        Console.WriteLine(root.ExifPackage.GpsPackage.LatitudeRef);
        Console.WriteLine(root.ExifPackage.GpsPackage.LongitudeRef);

        // ...
    }
}
```
{{< /tab >}}
{{< tab "exif.tiff" >}}
{{< tab-text >}}
`exif.tiff` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-exif-metadata/exif.tiff) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "read-basic-exif-properties.txt" >}}  
```text
Noor Haddad
(C) 2026 Harbor Lane Provisions. All rights reserved.
The North Pier distribution centre on opening day, 1 December 2026
Harbor Lane Studio
HL Press Camera 2
Harbor Lane Press Kit 1.0
640
427
HLS-2-004417
Noor Haddad
[TRUNCATED]
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-exif-metadata/ReadBasicExifProperties/read-basic-exif-properties.txt)
{{< /tab >}}
{{< /tabs >}}

## Reading all EXIF tags

In some cases, it's necessary to read all EXIF properties from a file, including custom ones. To achieve this the GroupDocs.Metadata API provides direct access to the EXIF tags extracted from a file.

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a file that contains EXIF metadata
2.  Extract the EXIF metadata package using the [IExif.ExifPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.exif/iexif/properties/exifpackage) property
3.  Iterate through all EXIF tags on different levels


{{< tabs "read-exif-tags" >}}
{{< tab "C#" >}}
```csharp
using System;
using System.Linq;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Common;
using GroupDocs.Metadata.Formats.Image;
using GroupDocs.Metadata.Standards.Exif;
// ...

using (Metadata metadata = new Metadata("exif.jpg"))
{
    IExif root = metadata.GetRootPackage() as IExif;
    if (root != null && root.ExifPackage != null)
    {
        const string pattern = "{0} = {1}";

        foreach (TiffTag tag in root.ExifPackage.ToList())
        {
            Console.WriteLine(pattern, tag.TagID, Show(tag.Value));
        }

        foreach (TiffTag tag in root.ExifPackage.ExifIfdPackage.ToList())
        {
            Console.WriteLine(pattern, tag.TagID, Show(tag.Value));
        }

        foreach (TiffTag tag in root.ExifPackage.GpsPackage.ToList())
        {
            Console.WriteLine(pattern, tag.TagID, Show(tag.Value));
        }
    }
}

// An array prints as its type name (System.Int32[]), so print its items
static object Show(PropertyValue value)
{
    if (value?.RawValue is byte[] bytes) return BitConverter.ToString(bytes);
    if (value?.RawValue is Array array) return string.Join(", ", array.Cast<object>());
    return value;
}
```
{{< /tab >}}
{{< tab "exif.jpg" >}}
{{< tab-text >}}
`exif.jpg` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-exif-metadata/exif.jpg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "read-exif-tags.txt" >}}  
```text
ImageDescription = The North Pier distribution centre on opening day, 1 December 2026
Make = Harbor Lane Studio
Model = HL Press Camera 2
Orientation = 1
XResolution = 300
YResolution = 300
ResolutionUnit = 2
Software = Harbor Lane Press Kit 1.0
DateTime = 2026:12:01 07:42:18
Artist = Noor Haddad
[TRUNCATED]
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-exif-metadata/ReadExifTags/read-exif-tags.txt)
{{< /tab >}}
{{< /tabs >}}

## Reading a specific EXIF tag

The GroupDocs.Metadata API also supports reading specific EXIF tags using an indexer. Follow below-mentioned steps to read a specific EXIF tag.

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a file that contains EXIF metadata
2.  Extract the EXIF metadata package using the [IExif.ExifPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.exif/iexif/properties/exifpackage) property
3.  Get a specific tag using the [ExifPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.exif/exifpackage) class [indexer](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.exif/exifdictionarybasepackage/properties/item)


{{< tabs "read-specific-exif-tag" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Image;
using GroupDocs.Metadata.Standards.Exif;
// ...

using (Metadata metadata = new Metadata("exif.tiff"))
{
    IExif root = metadata.GetRootPackage() as IExif;
    if (root != null && root.ExifPackage != null)
    {
        TiffAsciiTag software = (TiffAsciiTag)root.ExifPackage[TiffTagID.Software];
        if (software != null)
        {
            Console.WriteLine("Software: {0}", software.Value);
        }

        TiffUndefinedTag comment = (TiffUndefinedTag)root.ExifPackage.ExifIfdPackage[TiffTagID.UserComment];
        if (comment != null)
        {
            Console.WriteLine("Comment: {0}", comment.InterpretedValue);
        }
    }
}
```
{{< /tab >}}
{{< tab "exif.tiff" >}}
{{< tab-text >}}
`exif.tiff` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-exif-metadata/exif.tiff) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "read-specific-exif-tag.txt" >}}  
```text
Software: Harbor Lane Press Kit 1.0
Comment: Opening day, loading dock 3, first trucks out at 06:00
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-exif-metadata/ReadSpecificExifTag/read-specific-exif-tag.txt)
{{< /tab >}}
{{< /tabs >}}

## Updating EXIF properties

The GroupDocs.Metadata API facilitates the user to update EXIF metadata in a convenient way - using the [ExifPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.exif/exifpackage) class properties. Follow the below steps to update EXIF metadata in a file of any supported format.

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a file that contains EXIF metadata
2.  Extract the EXIF metadata package using the [IExif.ExifPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.exif/iexif/properties/exifpackage) property
3.  Assign values to desired EXIF properties
4.  [Save]({{< ref "metadata/net/developer-guide/advanced-usage/saving-files/_index.md" >}}) the changes


{{< tabs "update-exif-properties" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Metadata;
using GroupDocs.Metadata.Standards.Exif;
// ...

using (Metadata metadata = new Metadata("input.jpg"))
{
    IExif root = metadata.GetRootPackage() as IExif;
    if (root != null)
    {
        // Set the EXIF package if it's missing
        if (root.ExifPackage == null)
        {
            root.ExifPackage = new ExifPackage();
        }

        root.ExifPackage.Copyright = "Copyright (C) 2011-2019 GroupDocs. All Rights Reserved.";
        root.ExifPackage.ImageDescription = "test image";
        root.ExifPackage.Software = "GroupDocs.Metadata";

        // ...

        root.ExifPackage.ExifIfdPackage.BodySerialNumber = "test";
        root.ExifPackage.ExifIfdPackage.CameraOwnerName = "GroupDocs";
        root.ExifPackage.ExifIfdPackage.UserComment = "test comment";

        // ...

        metadata.Save("./output.jpg");
    }
}
```
{{< /tab >}}
{{< tab "input.jpg" >}}
{{< tab-text >}}
`input.jpg` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-exif-metadata/input.jpg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.jpg" >}}  
```text
Binary file (JPG, 55 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-exif-metadata/UpdateExifProperties/output.jpg)
{{< /tab >}}
{{< /tabs >}}

## Adding or updating custom EXIF tags

The GroupDocs.Metadata API allows adding or updating custom tags in an EXIF package.

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a file that contains EXIF metadata
2.  Extract the EXIF metadata package using the [IExif.ExifPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.exif/iexif/properties/exifpackage) property
3.  Set the EXIF package if it's missing
4.  Add any number of custom tags to the package
5.  [Save]({{< ref "metadata/net/developer-guide/advanced-usage/saving-files/_index.md" >}}) the changes


{{< tabs "set-custom-exif-tag" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Image;
using GroupDocs.Metadata.Standards.Exif;
// ...

using (Metadata metadata = new Metadata("exif.tiff"))
{
    IExif root = metadata.GetRootPackage() as IExif;
    if (root != null)
    {
        // Set the EXIF package if it's missing
        if (root.ExifPackage == null)
        {
            root.ExifPackage = new ExifPackage();
        }

        // Add a known property
        root.ExifPackage.Set(new TiffAsciiTag(TiffTagID.Artist, "test artist"));

        // Add a fully custom property (which is not described in the EXIF specification).
        // Please note that the chosen ID may intersect with the IDs used by some third party tools.
        root.ExifPackage.Set(new TiffAsciiTag((TiffTagID)65523, "custom"));

        metadata.Save("./output.tiff");
    }
}
```
{{< /tab >}}
{{< tab "exif.tiff" >}}
{{< tab-text >}}
`exif.tiff` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-exif-metadata/exif.tiff) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.tiff" >}}  
```text
Binary file (TIFF, 169 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-exif-metadata/SetCustomExifTag/output.tiff)
{{< /tab >}}
{{< /tabs >}}

Here is a full list of tags that can be added to an EXIF package:

*   [TiffAsciiTag](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.image/tiffasciitag)
*   [TiffByteTag](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.image/tiffbytetag)
*   [TiffDoubleTag](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.image/tiffdoubletag)
*   [TiffFloatTag](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.image/tifffloattag)
*   [TiffLongTag](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.image/tifflongtag)
*   [TiffRationalTag](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.image/tiffrationaltag)
*   [TiffSByteTag](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.image/tiffsbytetag)
*   [TiffShortTag](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.image/tiffshorttag)
*   [TiffSLongTag](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.image/tiffslongtag)
*   [TiffSRationalTag](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.image/tiffsrationaltag)
*   [TiffSShortTag](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.image/tiffsshorttag)
*   [TiffUndefinedTag](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.image/tiffundefinedtag)

## Removing EXIF metadata

To remove the EXIF package from a file just assign null to the [IExif.ExifPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.exif/iexif/properties/exifpackage) property. The code sample below shows how to remove EXIF metadata from a file.


{{< tabs "remove-exif-metadata" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Metadata;
using GroupDocs.Metadata.Standards.Exif;
// ...

using (Metadata metadata = new Metadata("exif.jpg"))
{
    IExif root = metadata.GetRootPackage() as IExif;
    if (root != null)
    {
        root.ExifPackage = null;
        metadata.Save("./output.jpg");
    }
}
```
{{< /tab >}}
{{< tab "exif.jpg" >}}
{{< tab-text >}}
`exif.jpg` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-exif-metadata/exif.jpg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.jpg" >}}  
```text
Binary file (JPG, 54 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-exif-metadata/RemoveExifMetadata/output.jpg)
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