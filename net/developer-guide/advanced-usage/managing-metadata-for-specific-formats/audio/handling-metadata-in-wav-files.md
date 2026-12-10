---
id: handling-metadata-in-wav-files
url: metadata/net/handling-metadata-in-wav-files
title: Handling metadata in WAV files
weight: 2
description: "This article explains about the API supports extracting metadata from WAV files"
keywords: extracting metadata, extracting metadata from WAV files
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
## Reading audio details

The GroupDocs.Metadata API supports extracting technical audio information from WAV files.

The following are the steps to read audio details.

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a WAV audio
2.  Get the root metadata package
3.  Extract  the native metadata package using the [WavRootPackage.WavPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.audio/wavrootpackage/properties/wavpackage) property
4.  Read the WAV audio properties


{{< tabs "wav-read-native-metadata-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Audio;
// ...

using (Metadata metadata = new Metadata("input.wav"))
{
    var root = metadata.GetRootPackage<WavRootPackage>();
    if (root.WavPackage != null)
    {
        Console.WriteLine(root.WavPackage.AudioFormat);
        Console.WriteLine(root.WavPackage.BitsPerSample);
        Console.WriteLine(root.WavPackage.BlockAlign);
        Console.WriteLine(root.WavPackage.ByteRate);
        Console.WriteLine(root.WavPackage.NumberOfChannels);
        Console.WriteLine(root.WavPackage.SampleRate);
    }
}
```
{{< /tab >}}
{{< tab "input.wav" >}}
{{< tab-text >}}
`input.wav` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/audio/handling-metadata-in-wav-files/input.wav) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "wav-read-native-metadata-properties.txt" >}}  
```text
1
16
2
44100
1
22050
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/audio/handling-metadata-in-wav-files/WavReadNativeMetadataProperties/wav-read-native-metadata-properties.txt)
{{< /tab >}}
{{< /tabs >}}

## Extract RIFF INFO chunk metadata

The WAV format is derived from the RIFF container which acts as a wrapper for various audio and video coding formats. As a derivative of RIFF, WAV files can be tagged with metadata in the INFO chunk. The chunk may include information such as the title of the work, the author, the creation date, and copyright information. Here is an example of how the RIFF INFO metadata can be extracted:


{{< tabs "wav-read-info-metadata" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Audio;
// ...

using (Metadata metadata = new Metadata("input.wav"))
{
    var root = metadata.GetRootPackage<WavRootPackage>();
    if (root.RiffInfoPackage != null)
    {
        Console.WriteLine(root.RiffInfoPackage.Artist);
        Console.WriteLine(root.RiffInfoPackage.Comment);
        Console.WriteLine(root.RiffInfoPackage.Copyright);
        Console.WriteLine(root.RiffInfoPackage.CreationDate);
        Console.WriteLine(root.RiffInfoPackage.Software);
        Console.WriteLine(root.RiffInfoPackage.Engineer);
        Console.WriteLine(root.RiffInfoPackage.Genre);

        // ...
    }
}
```
{{< /tab >}}
{{< tab "input.wav" >}}
{{< tab-text >}}
`input.wav` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/audio/handling-metadata-in-wav-files/input.wav) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "wav-read-info-metadata.txt" >}}  
```text
Ruth Okafor
Recorded at the North Pier dock on 1 December 2026
(C) 2026 Harbor Lane Provisions
2026-12-01
Windows speech synthesizer
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/audio/handling-metadata-in-wav-files/WavReadInfoMetadata/wav-read-info-metadata.txt)
{{< /tab >}}
{{< /tabs >}}

## Working with XMP metadata

GroupDocs.Metadata for .NET also allows managing XMP metadata in WAV files. For more details please refer to the following guide: [Handling metadata in WAV files]({{< ref "metadata/net/developer-guide/advanced-usage/managing-metadata-for-specific-formats/audio/handling-metadata-in-wav-files.md" >}})

## More resources
### GitHub examples
You may easily run the code above and see the feature in action in our GitHub examples:
*   [GroupDocs.Metadata for .NET examples](https://github.com/groupdocs-metadata/GroupDocs.Metadata-for-.NET)    
*   [GroupDocs.Metadata for Java examples](https://github.com/groupdocs-metadata/GroupDocs.Metadata-for-Java)    

### WAV metadata management demo App
The [WAV Metadata Editing](https://products.groupdocs.app/metadata/wav) app is available to view and edit metadata of WAV audio files, including artist, title, genre, copyright, and other RIFF INFO tags.
