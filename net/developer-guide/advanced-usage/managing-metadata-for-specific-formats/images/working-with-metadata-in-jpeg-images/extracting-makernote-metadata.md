---
id: extracting-makernote-metadata
url: metadata/net/extracting-makernote-metadata
title: Extracting MakerNote Metadata
weight: 1
description: ""
keywords: 
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
### What is MakerNote?

MakerNote metadata refers to image information that is written by digital cameras of different manufacturers. Usually, MakerNote metadata properties contain camera settings and some other conditions under which the shot was taken. Most manufacturers store MakerNote properties in a proprietary binary format derived from EXIF. GroupDocs.Metadata allows extracting MakerNote metadata saved by the following manufacturers:

*   Canon
*   Nikon
*   Panasonic
*   Sony

### Read all MakerNote Properties in the Form of TIFF/EXIF Tags

Utilizing the GroupDocs.Metadata API the user is able to read all metadata properties regardless of the exact MakerNote format.

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a raw image file that contains MakerNote metadata
2.  Extract the MakerNote package using the [MakerNotePackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.image/jpegrootpackage/properties/makernotepackage) property
3.  Iterate through the EXIF tags 

{{< tabs "maker-note-read-properties-as-tiff-tags" >}}
{{< tab "C#" >}}
```csharp
using System;
using System.Linq;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Common;
using GroupDocs.Metadata.Formats.Image;
// ...

using (Metadata metadata = new Metadata("canon_raw.jpg"))
{
    var root = metadata.GetRootPackage<JpegRootPackage>();
    if (root.MakerNotePackage != null)
    {
        foreach (var tag in root.MakerNotePackage.ToList())
        {
            // Please note that tag ids used by camera manufacturers may intersect with the ids defined in the TIFF/EXIF specification
            Console.WriteLine("{0} = {1}", (int) tag.TagID, Show(tag.Value));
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
{{< tab "canon_raw.jpg" >}}
{{< tab-text >}}
`canon_raw.jpg` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/images/working-with-metadata-in-jpeg-images/extracting-makernote-metadata/canon_raw.jpg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "maker-note-read-properties-as-tiff-tags.txt" >}}  
```text
1 = 92, 2, 0, 3, 0, 0, 0, 0, 0, 1, 0, 1, 0, 1, 0, 3, 18, 3, 0, 12289, 3, 0, 61, 70, 24, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0
6 = Canon EOS 5D Mark IV
7 = Firmware Version 1.3.3
8 = 1170042
9 = Noor Haddad
12 = 43021004
16 = 2147484489
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/images/working-with-metadata-in-jpeg-images/extracting-makernote-metadata/MakerNoteReadPropertiesAsTiffTags/maker-note-read-properties-as-tiff-tags.txt)
{{< /tab >}}
{{< /tabs >}}

To help you with interpreting extracted tags we implemented classes representing specific MakerNote metadata packages. Please cast the return value of the [MakerNotePackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.image/jpegrootpackage/properties/makernotepackage) property to one of the classes listed below to get more format-specific capabilities:

*   [CanonMakerNotePackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.exif.makernote/canonmakernotepackage)
*   [NikonMakerNotePackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.exif.makernote/nikonmakernotepackage)
*   [PanasonicMakerNotePackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.exif.makernote/panasonicmakernotepackage)
*   [SonyMakerNotePackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.exif.makernote/sonymakernotepackage)

### Read Canon MakerNote Properties

{{< tabs "maker-note-read-canon-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Image;
using GroupDocs.Metadata.Standards.Exif.MakerNote;
// ...

using (Metadata metadata = new Metadata("canon_raw.jpg"))
{
    var root = metadata.GetRootPackage<JpegRootPackage>();
    var makerNote = (CanonMakerNotePackage)root.MakerNotePackage;
    if (makerNote != null)
    {
        Console.WriteLine(makerNote.CanonFirmwareVersion);
        Console.WriteLine(makerNote.CanonImageType);
        Console.WriteLine(makerNote.OwnerName);
        Console.WriteLine(makerNote.CanonModelID);

        // ...

        if (makerNote.CameraSettings != null)
        {
            Console.WriteLine(makerNote.CameraSettings.AFPoint);
            Console.WriteLine(makerNote.CameraSettings.CameraIso);
            Console.WriteLine(makerNote.CameraSettings.Contrast);
            Console.WriteLine(makerNote.CameraSettings.DigitalZoom);

            // ...
        }
    }
}
```
{{< /tab >}}
{{< tab "canon_raw.jpg" >}}
{{< tab-text >}}
`canon_raw.jpg` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/images/working-with-metadata-in-jpeg-images/extracting-makernote-metadata/canon_raw.jpg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "maker-note-read-canon-properties.txt" >}}  
```text
Firmware Version 1.3.3
Canon EOS 5D Mark IV
Noor Haddad
2147484489
12289
18
1
0
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/images/working-with-metadata-in-jpeg-images/extracting-makernote-metadata/MakerNoteReadCanonProperties/maker-note-read-canon-properties.txt)
{{< /tab >}}
{{< /tabs >}}

### Read Nikon MakerNote Properties

{{< tabs "maker-note-read-nikon-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Image;
using GroupDocs.Metadata.Standards.Exif.MakerNote;
// ...

using (Metadata metadata = new Metadata("nikon_raw.jpg"))
{
    var root = metadata.GetRootPackage<JpegRootPackage>();
    var makerNote = (NikonMakerNotePackage) root.MakerNotePackage;
    if (makerNote != null)
    {
        Console.WriteLine(makerNote.ColorMode);
        Console.WriteLine(makerNote.FlashSetting);
        Console.WriteLine(makerNote.FlashType);
        Console.WriteLine(makerNote.FocusMode);
        Console.WriteLine(makerNote.Quality);
        Console.WriteLine(makerNote.Sharpness);

        // ...
    }
}
```
{{< /tab >}}
{{< tab "nikon_raw.jpg" >}}
{{< tab-text >}}
`nikon_raw.jpg` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/images/working-with-metadata-in-jpeg-images/extracting-makernote-metadata/nikon_raw.jpg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "maker-note-read-nikon-properties.txt" >}}  
```text
COLOR
NORMAL      
Built-in,TTL       
AF-S  
FINE   
NORMAL
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/images/working-with-metadata-in-jpeg-images/extracting-makernote-metadata/MakerNoteReadNikonProperties/maker-note-read-nikon-properties.txt)
{{< /tab >}}
{{< /tabs >}}

### Read Panasonic MakerNote Properties

{{< tabs "maker-note-read-panasonic-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Image;
using GroupDocs.Metadata.Standards.Exif.MakerNote;
// ...

using (Metadata metadata = new Metadata("panasonic_raw.jpg"))
{
    var root = metadata.GetRootPackage<JpegRootPackage>();
    var makerNote = (PanasonicMakerNotePackage) root.MakerNotePackage;

    if (makerNote != null)
    {
        Console.WriteLine(makerNote.AccessorySerialNumber);
        Console.WriteLine(makerNote.AccessoryType);
        Console.WriteLine(makerNote.MacroMode);
        Console.WriteLine(makerNote.LensSerialNumber);
        Console.WriteLine(makerNote.LensType);

        // ...
    }
}
```
{{< /tab >}}
{{< tab "panasonic_raw.jpg" >}}
{{< tab-text >}}
`panasonic_raw.jpg` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/images/working-with-metadata-in-jpeg-images/extracting-makernote-metadata/panasonic_raw.jpg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "maker-note-read-panasonic-properties.txt" >}}  
```text
0000000
NO-ACCESSORY
2
06HG2210417
LUMIX G VARIO 12-60/F3.5-5.6
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/images/working-with-metadata-in-jpeg-images/extracting-makernote-metadata/MakerNoteReadPanasonicProperties/maker-note-read-panasonic-properties.txt)
{{< /tab >}}
{{< /tabs >}}

### Read Sony MakerNote Properties


{{< tabs "maker-note-read-sony-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Image;
using GroupDocs.Metadata.Standards.Exif.MakerNote;
// ...

using (Metadata metadata = new Metadata("sony_raw.jpg"))
{
    var root = metadata.GetRootPackage<JpegRootPackage>();
    var makerNote = (SonyMakerNotePackage)root.MakerNotePackage;
    if (makerNote != null)
    {
        Console.WriteLine(makerNote.CreativeStyle);
        Console.WriteLine(makerNote.ColorMode);
        Console.WriteLine(makerNote.JpegQuality);
        Console.WriteLine(makerNote.Brightness);
        Console.WriteLine(makerNote.Sharpness);

        // ...
    }
}
```
{{< /tab >}}
{{< tab "sony_raw.jpg" >}}
{{< tab-text >}}
`sony_raw.jpg` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/images/working-with-metadata-in-jpeg-images/extracting-makernote-metadata/sony_raw.jpg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "maker-note-read-sony-properties.txt" >}}  
```text
Vivid
1
1
1
2
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/images/working-with-metadata-in-jpeg-images/extracting-makernote-metadata/MakerNoteReadSonyProperties/maker-note-read-sony-properties.txt)
{{< /tab >}}
{{< /tabs >}}
