---
id: load-a-file-of-a-specific-format
url: metadata/net/load-a-file-of-a-specific-format
title: Load a file of a specific format
weight: 3
description: "This example demonstrates how to load a file of some particular format."
keywords: load a file
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
This example demonstrates how to load a file of some particular format.


{{< tabs "loading-file-of-specific-format" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Common;
using GroupDocs.Metadata.Formats.Document;
using GroupDocs.Metadata.Options;
// ...

// Explicitly specifying the format of a file to load you can spare some time on detecting the format
var loadOptions = new LoadOptions(FileFormat.Spreadsheet);

using (Metadata metadata = new Metadata("input.xls", loadOptions))
{
    var root = metadata.GetRootPackage<SpreadsheetRootPackage>();

    // Use format-specific properties to extract or edit metadata
    Console.WriteLine(root.DocumentProperties.Author);

    // ...
}
```
{{< /tab >}}
{{< tab "input.xls" >}}
{{< tab-text >}}
`input.xls` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/loading-files/load-a-file-of-a-specific-format/input.xls) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "loading-file-of-specific-format.txt" >}}  
```text
Mateo Silva
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/loading-files/load-a-file-of-a-specific-format/LoadingFileOfSpecificFormat/loading-file-of-specific-format.txt)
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
