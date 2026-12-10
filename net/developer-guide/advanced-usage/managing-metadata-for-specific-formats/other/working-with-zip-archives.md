---
id: working-with-zip-archives
url: metadata/net/working-with-zip-archives
title: Working with ZIP archives
weight: 1
description: ""
keywords: 
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
## Get ZIP format metadata

The API allows detecting ZIP archives and reading format metadata. The following steps are needed to be followed:

*   [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a ZIP archive
*   Get the root metadata package
*   Extract  the native metadata package using [ZipRootPackage.ZipPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.archive/ziprootpackage/properties/zippackage)
*   Read the ZIP archive properties
*   Loop through [ZipPackage.Files](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.archive/zippackage/properties/files) to extract information about archived files 

The following code snippet shows how to get metadata from a ZIP archive.


{{< tabs "zip-read-native-metadata-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using System.Text;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Archive;
// ...

// The archive keeps one file name in code page 437 (DOS). .NET (Core) has only the Unicode code pages
// built in, so register the others before asking for one
Encoding.RegisterProvider(CodePagesEncodingProvider.Instance);
Encoding encoding = Encoding.GetEncoding(437);
using (Metadata metadata = new Metadata("input.zip"))
{
    var root = metadata.GetRootPackage<ZipRootPackage>();

    Console.WriteLine(root.ZipPackage.Comment);
    Console.WriteLine(root.ZipPackage.TotalEntries);

    foreach (var file in root.ZipPackage.Files)
    {
        Console.WriteLine(file.Name);
        Console.WriteLine(file.CompressedSize);
        Console.WriteLine(file.CompressionMethod);
        Console.WriteLine(file.Flags);
        Console.WriteLine(file.ModificationDateTime);
        Console.WriteLine(file.UncompressedSize);

        // Use a specific encoding for the file names
        Console.WriteLine(encoding.GetString(file.RawName));
    }
}
```
{{< /tab >}}
{{< tab "input.zip" >}}
{{< tab-text >}}
`input.zip` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/other/working-with-zip-archives/input.zip) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "zip-read-native-metadata-properties.txt" >}}  
```text
Harbor Lane Provisions - North Pier press kit, 16 December 2026
5
press-release.pdf
122627
Deflated
0
12/16/2026 8:00:00 AM
146325
press-release.pdf
photos/opening-photo.jpg
[TRUNCATED]
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/other/working-with-zip-archives/ZipReadNativeMetadataProperties/zip-read-native-metadata-properties.txt)
{{< /tab >}}
{{< /tabs >}}

## Updating the user comment

GroupDocs.Metadata for .NET allows you to update the user comment in a ZIP archive. The following steps are needed to be followed:

*   [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a ZIP archive
*   Get the root metadata package
*   Update the comment using the [ZipPackage.Comment](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.archive/zippackage/properties/comment) setter
*   Save the changes

The following code snippet demonstrates the usage of this feature.


{{< tabs "zip-update-archive-comment" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Archive;
// ...

using (Metadata metadata = new Metadata("input.zip"))
{
    var root = metadata.GetRootPackage<ZipRootPackage>();
    root.ZipPackage.Comment = "updated comment";

    metadata.Save("./output.zip");
}
```
{{< /tab >}}
{{< tab "input.zip" >}}
{{< tab-text >}}
`input.zip` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/other/working-with-zip-archives/input.zip) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.zip" >}}  
```text
Binary file (ZIP, 249 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/other/working-with-zip-archives/ZipUpdateArchiveComment/output.zip)
{{< /tab >}}
{{< /tabs >}}

## Removing the user comment

GroupDocs.Metadata for .NET allows you to remove the user comment associated with a ZIP archive. The following code snippet demonstrates the usage of this feature.


{{< tabs "zip-remove-archive-comment" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Archive;
// ...

using (Metadata metadata = new Metadata("input.zip"))
{
    var root = metadata.GetRootPackage<ZipRootPackage>();
    root.ZipPackage.Comment = null;

    metadata.Save("./output.zip");
}
```
{{< /tab >}}
{{< tab "input.zip" >}}
{{< tab-text >}}
`input.zip` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/other/working-with-zip-archives/input.zip) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.zip" >}}  
```text
Binary file (ZIP, 249 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/other/working-with-zip-archives/ZipRemoveArchiveComment/output.zip)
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