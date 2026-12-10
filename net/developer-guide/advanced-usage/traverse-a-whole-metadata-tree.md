---
id: traverse-a-whole-metadata-tree
url: metadata/net/traverse-a-whole-metadata-tree
title: Traverse a whole metadata tree
weight: 6
description: " This article explains that the GroupDocs.Metadata represents any loaded file as a tree consisting of metadata properties and nested metadata packages. You can easily iterate through the metadata tree"
keywords: metadata properties, metadata tree, Traverse a whole metadata tree
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
In some cases, it's required to get access to all properties extracted from a document, video, image, etc. GroupDocs.Metadata represents any loaded file as a tree consisting of metadata properties and nested metadata packages. You can easily iterate through the metadata tree using the code snippet below:

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a file to examine
2.  Obtain the [RootMetadataPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.common/rootmetadatapackage) instance which is the root of the whole metadata tree extracted from the file
3.  Use any algorithm of your choice to traverse the tree.


{{< tabs "traverse-whole-metadata-tree" >}}
{{< tab "C#" >}}
```csharp
using System;
using System.Linq;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Common;
// ...

using (Metadata metadata = new Metadata("xmp.jpg"))
{
    DisplayMetadataTree(metadata.GetRootPackage(), 0);
}

static void DisplayMetadataTree(MetadataPackage package, int indent)
{
    if (package != null)
    {
        var stringMetadataType = package.MetadataType.ToString();
        Console.WriteLine(stringMetadataType.PadLeft(stringMetadataType.Length + indent));
        foreach (MetadataProperty property in package)
        {
            string stringPropertyRepresentation = string.Format("Name: {0}, Value: {1}", property.Name, Show(property.Value));
            Console.WriteLine(stringPropertyRepresentation.PadLeft(stringPropertyRepresentation.Length + indent + 1));
            if (property.Value != null)
            {
                switch (property.Value.Type)
                {
                    case MetadataPropertyType.Metadata:
                        DisplayMetadataTree(property.Value.ToClass<MetadataPackage>(), indent + 2);
                        break;
                    case MetadataPropertyType.MetadataArray:
                        foreach (var item in property.Value.ToArray<MetadataPackage>())
                        {
                            DisplayMetadataTree(item, indent + 2);
                        }
                        break;
                }
            }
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
{{< tab "xmp.jpg" >}}
{{< tab-text >}}
`xmp.jpg` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/traverse-a-whole-metadata-tree/xmp.jpg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "traverse-whole-metadata-tree.txt" >}}  
```text
Root
 Name: FileType, Value: GroupDocs.Metadata.Formats.Image.ImageTypePackage
  FileFormat
   Name: FileFormat, Value: 9
   Name: MimeType, Value: image/jpeg
   Name: Extension, Value: .jpg
   Name: ByteOrder, Value: 1
   Name: Width, Value: 800
   Name: Height, Value: 533
 Name: Xmp, Value: GroupDocs.Metadata.Standards.Xmp.XmpPacketWrapper
[TRUNCATED]
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/traverse-a-whole-metadata-tree/TraverseWholeMetadataTree/traverse-whole-metadata-tree.txt)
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