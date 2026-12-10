---
id: working-with-xmp-metadata
url: metadata/net/working-with-xmp-metadata
title: Working with XMP metadata
weight: 3
description: "This article shows how to access XMP metadata in a file of any supported format."
keywords: XMP, XMP metadata
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
## What is XMP?

The Extensible Metadata Platform (XMP) is an XML-based ISO metadata standard, originally created by Adobe Systems Inc. It defines a data structure, serialization model and basic metadata properties intended to form a unified metadata package that can be embedded into different media formats. The defined XMP data model can be used to store any set of metadata properties. These can be simple name/value pairs, structured values or lists of values. The data can be nested as well.

{{< alert style="info" >}}Please find more information on the XMP standard at https://en.wikipedia.org/wiki/Extensible_Metadata_Platform{{< /alert >}}

## Reading XMP properties

To access XMP metadata in a file of any supported format, GroupDocs.Metadata provides the [IXmp.XmpPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.xmp/ixmp/properties/xmppackage) property. The following are the steps to read XMP metadata:

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a file that contains XMP metadata
2.  Extract the XMP metadata package using the [IXmp.XmpPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.xmp/ixmp/properties/xmppackage) property

The following code snippet gets XMP properties of a PNG image and displays them on the screen. 


{{< tabs "read-xmp-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Standards.Xmp;
// ...

using (Metadata metadata = new Metadata("xmp.png"))
{
    IXmp root = metadata.GetRootPackage() as IXmp;
    if (root != null && root.XmpPackage != null)
    {
        if (root.XmpPackage.Schemes.XmpBasic != null)
        {
            Console.WriteLine(root.XmpPackage.Schemes.XmpBasic.CreatorTool);
            Console.WriteLine(root.XmpPackage.Schemes.XmpBasic.CreateDate);
            Console.WriteLine(root.XmpPackage.Schemes.XmpBasic.ModifyDate);
            Console.WriteLine(root.XmpPackage.Schemes.XmpBasic.Label);
            Console.WriteLine(root.XmpPackage.Schemes.XmpBasic.Nickname);

            // ...
        }

        if (root.XmpPackage.Schemes.DublinCore != null)
        {
            Console.WriteLine(root.XmpPackage.Schemes.DublinCore.Format);
            Console.WriteLine(root.XmpPackage.Schemes.DublinCore.Coverage);
            Console.WriteLine(root.XmpPackage.Schemes.DublinCore.Identifier);
            Console.WriteLine(root.XmpPackage.Schemes.DublinCore.Source);

            // ...
        }

        if (root.XmpPackage.Schemes.Photoshop != null)
        {
            Console.WriteLine(root.XmpPackage.Schemes.Photoshop.ColorMode);
            Console.WriteLine(root.XmpPackage.Schemes.Photoshop.IccProfile);
            Console.WriteLine(root.XmpPackage.Schemes.Photoshop.Country);
            Console.WriteLine(root.XmpPackage.Schemes.Photoshop.City);
            Console.WriteLine(root.XmpPackage.Schemes.Photoshop.DateCreated);

            // ...
        }

        // ...
    }
}
```
{{< /tab >}}
{{< tab "xmp.png" >}}
{{< tab-text >}}
`xmp.png` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-xmp-metadata/xmp.png) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "read-xmp-properties.txt" >}}  
```text
Harbor Lane Press Kit 1.0
11/24/2026 4:00:00 PM
12/16/2026 11:00:00 AM
Approved
north-pier-opening
image/png
Port Ellery, North Pier
HLP-POSTER-2026-12

Rgb
[TRUNCATED]
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-xmp-metadata/ReadXmpProperties/read-xmp-properties.txt)
{{< /tab >}}
{{< /tabs >}}

Here is a full list of supported XMP schemes:

*   [XmpBasicJobTicketPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.xmp.schemes/xmpbasicjobticketpackage)
*   [XmpBasicPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.xmp.schemes/xmpbasicpackage)
*   [XmpCameraRawPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.xmp.schemes/xmpcamerarawpackage)
*   [XmpDublinCorePackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.xmp.schemes/xmpdublincorepackage)
*   [XmpDynamicMediaPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.xmp.schemes/xmpdynamicmediapackage)
*   [XmpIptcCorePackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.xmp.schemes/xmpiptccorepackage)
*   [XmpIptcExtensionPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.xmp.schemes/xmpiptcextensionpackage)
*   [XmpIptcIimPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.xmp.schemes/xmpiptciimpackage)
*   [XmpMediaManagementPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.xmp.schemes/xmpmediamanagementpackage)
*   [XmpPagedTextPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.xmp.schemes/xmppagedtextpackage)
*   [XmpPdfPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.xmp.schemes/xmppdfpackage)
*   [XmpPhotoshopPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.xmp.schemes/xmpphotoshoppackage)
*   [XmpRightsManagementPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.xmp.schemes/xmprightsmanagementpackage)

{{< alert style="info" >}}GroupDocs.Metadata also provides an API allowing users to work with fully custom XMP schemes/packages. Please refer to this code snippet to learn more.{{< /alert >}}

## Updating XMP properties

The GroupDocs.Metadata API facilitates the user to update XMP metadata in a convenient way - using the [XmpPacketWrapper](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.xmp/xmppacketwrapper) class properties. Follow the below steps to update XMP metadata in a file of any supported format.

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a file that contains XMP metadata
2.  Extract the XMP metadata package using the [IXmp.XmpPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.xmp/ixmp/properties/xmppackage) property
3.  Assign values to desired XMP properties
4.  [Save]({{< ref "metadata/net/developer-guide/advanced-usage/saving-files/_index.md" >}}) the changes


{{< tabs "update-xmp-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Standards.Xmp;
using GroupDocs.Metadata.Standards.Xmp.Schemes;
// ...

using (Metadata metadata = new Metadata("xmp.gif"))
{
    IXmp root = metadata.GetRootPackage() as IXmp;
    if (root != null && root.XmpPackage != null)
    {
        // if there is no such scheme in the XMP package we should create it
        if (root.XmpPackage.Schemes.DublinCore == null)
        {
            root.XmpPackage.Schemes.DublinCore = new XmpDublinCorePackage();
        }
        root.XmpPackage.Schemes.DublinCore.Format = "image/gif";
        root.XmpPackage.Schemes.DublinCore.SetRights("Copyright (C) 2011-2019 GroupDocs. All Rights Reserved");
        root.XmpPackage.Schemes.DublinCore.SetSubject("test");

        if (root.XmpPackage.Schemes.CameraRaw == null)
        {
            root.XmpPackage.Schemes.CameraRaw = new XmpCameraRawPackage();
        }
        root.XmpPackage.Schemes.CameraRaw.Shadows = 50;
        root.XmpPackage.Schemes.CameraRaw.AutoBrightness = true;
        root.XmpPackage.Schemes.CameraRaw.AutoExposure = true;
        root.XmpPackage.Schemes.CameraRaw.CameraProfile = "test";
        root.XmpPackage.Schemes.CameraRaw.Exposure = 0.0001;

        // If you don't want to keep the old values just replace the whole scheme
        root.XmpPackage.Schemes.XmpBasic = new XmpBasicPackage();
        root.XmpPackage.Schemes.XmpBasic.CreateDate = DateTime.Today;
        root.XmpPackage.Schemes.XmpBasic.BaseUrl = "https://groupdocs.com";
        root.XmpPackage.Schemes.XmpBasic.Rating = 5;
        root.XmpPackage.Schemes.BasicJobTicket = new XmpBasicJobTicketPackage();

        // Set a complex type property
        root.XmpPackage.Schemes.BasicJobTicket.Jobs = new[]
        {
            new XmpJob
            {
                ID = "1",
                Name = "test job",
                Url = "https://groupdocs.com"
            },
        };

        // ...

        metadata.Save("./output.gif");
    }
}
```
{{< /tab >}}
{{< tab "xmp.gif" >}}
{{< tab-text >}}
`xmp.gif` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-xmp-metadata/xmp.gif) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.gif" >}}  
```text
Binary file (GIF, 15 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-xmp-metadata/UpdateXmpProperties/output.gif)
{{< /tab >}}
{{< /tabs >}}

## Adding a custom XMP package

The GroupDocs.Metadata API provides access to a number of commonly used XMP schemes. But it also allows you to create fully custom XMP packages containing user-defined properties. The example below demonstrates how to create and add a custom XMP package to a file.


{{< tabs "add-custom-xmp-package" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Standards.Xmp;
// ...

using (Metadata metadata = new Metadata("input.jpg"))
{
    IXmp root = metadata.GetRootPackage() as IXmp;
    if (root != null)
    {
        var packet = new XmpPacketWrapper();

        var custom = new XmpPackage("gd", "https://groupdocs.com");
        custom.Set("gd:Copyright", "Copyright (C) 2011-2019 GroupDocs. All Rights Reserved.");
        custom.Set("gd:CreationDate", DateTime.Today);
        custom.Set("gd:Company", XmpArray.From(new [] { "Aspose", "GroupDocs" }, XmpArrayType.Ordered));
        packet.AddPackage(custom);

        root.XmpPackage = packet;

        metadata.Save("./output.jpg");
    }
}
```
{{< /tab >}}
{{< tab "input.jpg" >}}
{{< tab-text >}}
`input.jpg` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-xmp-metadata/input.jpg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.jpg" >}}  
```text
Binary file (JPG, 63 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-xmp-metadata/AddCustomXmpPackage/output.jpg)
{{< /tab >}}
{{< /tabs >}}

## Removing XMP metadata

To remove the XMP package from a file just assign null to the [IXmp.XmpPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.xmp/ixmp/properties/xmppackage) property. The code sample below shows how to remove XMP metadata from a file.


{{< tabs "remove-xmp-metadata" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Metadata;
using GroupDocs.Metadata.Standards.Xmp;
// ...

using (Metadata metadata = new Metadata("xmp.jpg"))
{
    IXmp root = metadata.GetRootPackage() as IXmp;
    if (root != null)
    {
        root.XmpPackage = null;

        metadata.Save("./output.jpg");
    }
}
```
{{< /tab >}}
{{< tab "xmp.jpg" >}}
{{< tab-text >}}
`xmp.jpg` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-xmp-metadata/xmp.jpg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.jpg" >}}  
```text
Binary file (JPG, 107 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-xmp-metadata/RemoveXmpMetadata/output.jpg)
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