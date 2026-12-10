---
id: extracting-metadata
url: metadata/net/extracting-metadata
title: Extracting metadata
weight: 2
description: "This article shows how to extract metadata properties from your files in C# .NET solution programmatically with GroupDocs.Metadata for .NET"
keywords: C# .NET DOC DOCX PDF XLS XLSX PPT PPTX JPG TIFF PNG Metadata
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
Using the GroupDocs.Metadata for .NET you can easily extract metadata from PDF, DOC, PPT, XLS and many other files of different types in your .NET solution.

GroupDocs.Metadata for .NET supports many file formats. See full list at [supported file formats]({{< ref "metadata/net/getting-started/supported-document-formats.md" >}}) article.

You don't need to worry about the exact file format and metadata standards it can deal with. The same code will work for all supported formats in the same way.

Most commonly used metadata properties are marked with tags that allow searching them across all supported files in various metadata packages. All tags defined in GroupDocs.Metadata are divided into categories that make it easier to find a required tag.

In this article we would like to demonstrate some advanced usage of tags, categories and other attributes of metadata properties.

The following steps and C# code sample below show **how to extract metadata properties from your files in .NET solution**:

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a file to be searched for metadata properties
2.  Make up a predicate to examine all extracted metadata properties
3.  Pass the predicate to the [FindProperties](https://reference.groupdocs.com/net/metadata/groupdocs.metadata/metadata/methods/findproperties) method
4.  Iterate through the found properties

### Extracting Metadata Properties By Tag

{{< tabs "extract-content-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using System.Linq;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Common;
using GroupDocs.Metadata.Tagging;
// ...

using (Metadata metadata = new Metadata("input.docx"))
{
    // Fetch all metadata properties that fall into a particular category
    var properties = metadata.FindProperties(p => p.Tags.Any(t => t.Category == Tags.Content));
    Console.WriteLine("The metadata properties describing some characteristics of the file content: title, keywords, language, etc.");
    foreach (var property in properties)
    {
        Console.WriteLine("{0} = {1}", property.Name, Show(property.Value));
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
{{< tab "input.docx" >}}
{{< tab-text >}}
`input.docx` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/extracting-metadata/input.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "extract-content-properties.txt" >}}  
```text
The metadata properties describing some characteristics of the file content: title, keywords, language, etc.
FileFormat = 3
MimeType = application/vnd.openxmlformats-officedocument.wordprocessingml.document
WordProcessingFileFormat = 3
Category = Contracts
Comments = Sent to Northwind for signature on 9 December 2026
ContentStatus = Final draft
Keywords = supply agreement; coffee; 2027; Northwind
RevisionNumber = 7
Subject = Supply of roasted and green coffee to North Pier, 2027
[TRUNCATED]
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/extracting-metadata/ExtractContentProperties/extract-content-properties.txt)
{{< /tab >}}
{{< /tabs >}}

### Extracting Metadata Properties By Type And Value

{{< tabs "extract-date-properties-of-a-year" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Common;
// ...

using (Metadata metadata = new Metadata("input.docx"))
{
    // Fetch all properties having a specific type and value
    const int year = 2026;
    var properties = metadata.FindProperties(p => p.Value.Type == MetadataPropertyType.DateTime &&
                                                  p.Value.ToStruct(DateTime.MinValue).Year == year);
    Console.WriteLine("All datetime properties with the year value equal to {0}", year);
    foreach (var property in properties)
    {
        Console.WriteLine("{0} = {1}", property.Name, property.Value);
    }
}
```
{{< /tab >}}
{{< tab "input.docx" >}}
{{< tab-text >}}
`input.docx` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/extracting-metadata/input.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "extract-date-properties-of-a-year.txt" >}}  
```text
All datetime properties with the year value equal to 2026
CreateTime = 11/25/2026 10:00:00
LastSavedTime = 12/09/2026 11:00:00
RevisionDateTime = 12/08/2026 16:00:00
RevisionDateTime = 12/08/2026 16:00:00
CommentCreatedDate = 12/08/2026 15:00:00
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/extracting-metadata/ExtractDatePropertiesOfAYear/extract-date-properties-of-a-year.txt)
{{< /tab >}}
{{< /tabs >}}

### Extracting Metadata Properties By Specified Regex Expression

{{< tabs "extract-properties-by-name-regex" >}}
{{< tab "C#" >}}
```csharp
using System;
using System.Text.RegularExpressions;
using GroupDocs.Metadata;
// ...

using (Metadata metadata = new Metadata("input.docx"))
{
    // Fetch all properties whose names match the specified regex
    const string pattern = "^author|company|(.+date.*)$";
    Regex regex = new Regex(pattern, RegexOptions.IgnoreCase);
    var properties = metadata.FindProperties(p => regex.IsMatch(p.Name));
    Console.WriteLine("All properties whose names match the following regex: {0}", pattern);
    foreach (var property in properties)
    {
        Console.WriteLine("{0} = {1}", property.Name, property.Value);
    }
}
```
{{< /tab >}}
{{< tab "input.docx" >}}
{{< tab-text >}}
`input.docx` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/extracting-metadata/input.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "extract-properties-by-name-regex.txt" >}}  
```text
All properties whose names match the following regex: ^author|company|(.+date.*)$
Author = Lena Park
Company = Harbor Lane Provisions
Renewal notice date = 11/30/2027 00:00:00
RevisionDateTime = 12/08/2026 16:00:00
RevisionDateTime = 12/08/2026 16:00:00
CommentCreatedDate = 12/08/2026 15:00:00
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/extracting-metadata/ExtractPropertiesByNameRegex/extract-properties-by-name-regex.txt)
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