---
id: working-with-torrent-files
url: metadata/net/working-with-torrent-files
title: Working with TORRENT files
weight: 7
description: ""
keywords: 
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
In the BitTorrent file distribution system, a torrent file or METAINFO is a computer file that contains metadata about files and folders to be distributed, and usually also a list of the network locations of trackers, which are computers that help participants in the system find each other and form efficient distribution groups called swarms. A torrent file does not contain the content to be distributed; it only contains information about those files, such as their names, sizes, folder structure, and cryptographic hash values for verifying file integrity. 

{{< alert style="info" >}}For more information on torrent files please refer to this article: https://en.wikipedia.org/wiki/Torrent_file{{< /alert >}}

## Reading TORRENT file metadata

To get TORRENT file metadata, the following steps are needed to be followed:

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a TORRENT file
2.  Get the root metadata package
3.  Extract  the native metadata package using [TorrentRootPackage.TorrentPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.peer2peer/torrentrootpackage/properties/torrentpackage)
4.  Read the TORRENT file properties


{{< tabs "torrent-read-native-metadata-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Peer2Peer;
// ...

using (Metadata metadata = new Metadata("input.torrent"))
{
    var root = metadata.GetRootPackage<TorrentRootPackage>();

    Console.WriteLine(root.TorrentPackage.Announce);
    Console.WriteLine(root.TorrentPackage.Comment);
    Console.WriteLine(root.TorrentPackage.CreatedBy);
    Console.WriteLine(root.TorrentPackage.CreationDate);

    foreach (var file in root.TorrentPackage.SharedFiles)
    {
        Console.WriteLine(file.Name);
        Console.WriteLine(file.Length);
    }

    // ...
}
```
{{< /tab >}}
{{< tab "input.torrent" >}}
{{< tab-text >}}
`input.torrent` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/other/working-with-torrent-files/input.torrent) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "torrent-read-native-metadata-properties.txt" >}}  
```text
https://tracker.harborlane.example/announce
Harbor Lane Provisions - North Pier press kit, 16 December 2026
Harbor Lane Press Kit 1.0
12/16/2026 8:00:00 AM
north-pier-press-kit\press-release.pdf
146325
north-pier-press-kit\photos\opening-photo.jpg
63668
north-pier-press-kit\photos\captioned-photo.jpg
84216
[TRUNCATED]
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/other/working-with-torrent-files/TorrentReadNativeMetadataProperties/torrent-read-native-metadata-properties.txt)
{{< /tab >}}
{{< /tabs >}}

## Updating TORRENT file metadata

The GroupDocs.Metadata API also supports updating some metadata properties of a TORRENT file. Please see the code snippet below to learn how to do that.


{{< tabs "torrent-update-native-metadata-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Peer2Peer;
// ...

using (Metadata metadata = new Metadata("input.torrent"))
{
    var root = metadata.GetRootPackage<TorrentRootPackage>();
    Console.WriteLine(root.TorrentPackage.Announce);
    Console.WriteLine(root.TorrentPackage.Comment);
    Console.WriteLine(root.TorrentPackage.CreatedBy);
    Console.WriteLine(root.TorrentPackage.CreationDate);

    foreach (var file in root.TorrentPackage.SharedFiles)
    {
        Console.WriteLine(file.Name);
        Console.WriteLine(file.Length);
    }

    // ...
}
```
{{< /tab >}}
{{< tab "input.torrent" >}}
{{< tab-text >}}
`input.torrent` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/other/working-with-torrent-files/input.torrent) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "torrent-update-native-metadata-properties.txt" >}}  
```text
https://tracker.harborlane.example/announce
Harbor Lane Provisions - North Pier press kit, 16 December 2026
Harbor Lane Press Kit 1.0
12/16/2026 8:00:00 AM
north-pier-press-kit\press-release.pdf
146325
north-pier-press-kit\photos\opening-photo.jpg
63668
north-pier-press-kit\photos\captioned-photo.jpg
84216
[TRUNCATED]
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/other/working-with-torrent-files/TorrentUpdateNativeMetadataProperties/torrent-update-native-metadata-properties.txt)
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