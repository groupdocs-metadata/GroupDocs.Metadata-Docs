---
id: working-with-interpreted-values
url: metadata/net/working-with-interpreted-values
title: Working with interpreted values
weight: 8
description: "This article contains a good example of numeric flag or enumeration."
keywords: particular metadata property
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
Sometimes it's not really obvious what a particular metadata property is supposed to mean. A good example of such vague property is a numeric flag or enumeration. For example, here is the description of the EXIF ExposureProgram tag taken from the official EXIF specification:

{{< alert style="info" >}}
The class of the program used by the camera to set exposure when the picture is taken. The tag values are as follows.

0 = Not defined

1 = Manual

2 = Normal program

3 = Aperture priority

4 = Shutter priority

5 = Creative program

6 = Action program

7 = Portrait mode

8 = Landscape mode

{{< /alert >}}

As you can see, all modes are represented by numeric values. If you are not familiar with the specification, you will get a hard time converting these bare numbers to something meaningful. This is where interpreted values come into play. They provide a user-friendly description of the original property value. The code snippet below demonstrates how to extract the ExposureProgram property and display its original value and interpreted value.


{{< tabs "read-interpreted-exposure-program" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Image;
using GroupDocs.Metadata.Standards.Exif;
// ...

using (Metadata metadata = new Metadata("input.jpg"))
{
    var root = (IExif)metadata.GetRootPackage();
    if (root.ExifPackage != null)
    {
        var property = root.ExifPackage.ExifIfdPackage[TiffTagID.ExposureProgram] as TiffShortTag;
        if (property != null)
        {
            Console.WriteLine(property.TagValue[0]); // 2
            Console.WriteLine(property.InterpretedValue); // Normal program
        }
    }
}
```
{{< /tab >}}
{{< tab "input.jpg" >}}
{{< tab-text >}}
`input.jpg` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/working-with-interpreted-values/input.jpg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "read-interpreted-exposure-program.txt" >}}  
```text
3
Aperture priority
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/working-with-interpreted-values/ReadInterpretedExposureProgram/read-interpreted-exposure-program.txt)
{{< /tab >}}
{{< /tabs >}}

From release to release, we add interpreters to metadata properties extracted from various formats. To get a full list of properties having interpreted values for a particular file please use the below example:


{{< tabs "working-with-interpreted-values" >}}
{{< tab "C#" >}}
```csharp
using System;
using System.Linq;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Common;
// ...

using (Metadata metadata = new Metadata("input.jpg"))
{
    var properties = metadata.FindProperties(p => p.InterpretedValue != null);
    foreach (var property in properties)
    {
        Console.WriteLine(property.Name);
        Console.WriteLine(Show(property.Value));
        Console.WriteLine(Show(property.InterpretedValue));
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
{{< tab "input.jpg" >}}
{{< tab-text >}}
`input.jpg` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/working-with-interpreted-values/input.jpg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "working-with-interpreted-values.txt" >}}  
```text
FileFormat
9
Jpeg
ByteOrder
1
BigEndian
Orientation
1
Horizontal (normal)
XResolution
[TRUNCATED]
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/working-with-interpreted-values/WorkingWithInterpretedValues/working-with-interpreted-values.txt)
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