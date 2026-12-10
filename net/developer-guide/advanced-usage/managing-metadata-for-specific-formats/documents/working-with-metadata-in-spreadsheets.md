---
id: working-with-metadata-in-spreadsheets
url: metadata/net/working-with-metadata-in-spreadsheets
title: Working with metadata in Spreadsheets
weight: 2
description: ""
keywords: 
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
GroupDocs.Metadata for .NET provides functionality that allows working with different kinds of spreadsheet formats such as XLS, XLSX, ODS, etc. For the full list of supported document formats please refer to [Supported Document Formats]({{< ref "metadata/net/getting-started/supported-document-formats.md" >}}).

## Detecting the exact type of a document

The following sample of code will help you to detect the exact type of a loaded spreadsheet and extract some additional file format information.

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a Spreadsheet document
2.  Extract the root metadata package
3.  Use the [FileType](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.document/spreadsheetrootpackage/properties/filetype) property to obtain file format information


{{< tabs "spreadsheet-read-file-format-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Document;
// ...

using (Metadata metadata = new Metadata("input.xlsx"))
{
    var root = metadata.GetRootPackage<SpreadsheetRootPackage>();

    Console.WriteLine(root.FileType.FileFormat);
    Console.WriteLine(root.FileType.SpreadsheetFormat);
    Console.WriteLine(root.FileType.MimeType);
    Console.WriteLine(root.FileType.Extension);
}
```
{{< /tab >}}
{{< tab "input.xlsx" >}}
{{< tab-text >}}
`input.xlsx` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-spreadsheets/input.xlsx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "spreadsheet-read-file-format-properties.txt" >}}  
```text
Spreadsheet
Xlsx
application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
.xlsx
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-spreadsheets/SpreadsheetReadFileFormatProperties/spreadsheet-read-file-format-properties.txt)
{{< /tab >}}
{{< /tabs >}}

## Reading built-in metadata properties

To access built-in metadata of a spreadsheet, please use the [DocumentProperties](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.document.documentrootpackage/1/properties/documentproperties) property defined in the [DocumentRootPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.document.documentrootpackage/1) class.

The following code snippet extracts built-in metadata properties and displays them on the screen.


{{< tabs "spreadsheet-read-built-in-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Document;
// ...

using (Metadata metadata = new Metadata("input.xlsx"))
{
    var root = metadata.GetRootPackage<SpreadsheetRootPackage>();

    Console.WriteLine(root.DocumentProperties.Author);
    Console.WriteLine(root.DocumentProperties.CreatedTime);
    Console.WriteLine(root.DocumentProperties.Company);
    Console.WriteLine(root.DocumentProperties.Category);
    Console.WriteLine(root.DocumentProperties.Keywords);
    Console.WriteLine(root.DocumentProperties.Language);
    Console.WriteLine(root.DocumentProperties.ContentType);

    // ...
}
```
{{< /tab >}}
{{< tab "input.xlsx" >}}
{{< tab-text >}}
`input.xlsx` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-spreadsheets/input.xlsx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "spreadsheet-read-built-in-properties.txt" >}}  
```text
Mateo Silva
10/1/2026 9:00:00 AM
Harbor Lane Provisions
Sales reports
sales; Q4 2026; North Pier
en-US
Sales report
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-spreadsheets/SpreadsheetReadBuiltInProperties/spreadsheet-read-built-in-properties.txt)
{{< /tab >}}
{{< /tabs >}}

## Reading custom metadata properties

If you need to extract custom metadata properties of a spreadsheet please follow the code sample below.


{{< tabs "spreadsheet-read-custom-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using System.Linq;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Document;
using GroupDocs.Metadata.Tagging;
// ...

using (Metadata metadata = new Metadata("input.xls"))
{
    var root = metadata.GetRootPackage<SpreadsheetRootPackage>();

    var customProperties = root.DocumentProperties.FindProperties(p => !p.Tags.Contains(Tags.Document.BuiltIn));
    foreach (var property in customProperties)
    {
        Console.WriteLine("{0} = {1}", property.Name, property.Value);
    }

    // Extract only content type properties if required
    foreach (var contentTypeProperty in root.DocumentProperties.ContentTypeProperties.ToList())
    {
        Console.WriteLine("{0}, {1} = {2}", contentTypeProperty.SpreadsheetPropertyType, contentTypeProperty.Name, contentTypeProperty.SpreadsheetPropertyValue);
    }
}
```
{{< /tab >}}
{{< tab "input.xls" >}}
{{< tab-text >}}
`input.xls` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-spreadsheets/input.xls) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "spreadsheet-read-custom-properties.txt" >}}  
```text
Region = Port Ellery coast
Quarter = 4
Final = False
ReportOwner = Mateo Silva
ReviewDate = 2026-12-15T09:30:00
Text, ReportOwner = Mateo Silva
DateTime, ReviewDate = 2026-12-15T09:30:00
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-spreadsheets/SpreadsheetReadCustomProperties/spreadsheet-read-custom-properties.txt)
{{< /tab >}}
{{< /tabs >}}

As you can see the code sample uses the GroupDocs.Metadata search engine to retrieve all properties that are not marked with the BuiltIn tag. Since we call the [FindProperties](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.common/metadatapackage/methods/findproperties) method for a certain metadata package (instance of the [SpreadsheetPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.document/spreadsheetpackage) class), the search result will contain only metadata properties that are specific for spreadsheets. 

## Inspecting spreadsheets

The inspection feature that is introduced in this section doesn't work with metadata directly but extracts some useful pieces of information that can be considered as metadata under some circumstances. For example, you may want to obtain information about digital signatures associated with a spreadsheet, extract user comments from the spreadsheet content, obtain hidden sheets, etc. Please follow the example below to learn how to do that.

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a Spreadsheet document
2.  Extract the root metadata package
3.  Use the [InspectionPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.document/spreadsheetrootpackage/properties/inspectionpackage) property to inspect the document


{{< tabs "spreadsheet-read-inspection-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Document;
// ...

using (Metadata metadata = new Metadata("input.xls"))
{
    var root = metadata.GetRootPackage<SpreadsheetRootPackage>();
    if (root.InspectionPackage.Comments != null)
    {
        foreach (var comment in root.InspectionPackage.Comments)
        {
            Console.WriteLine(comment.Author);
            Console.WriteLine(comment.Text);
            Console.WriteLine(comment.SheetNumber);
            Console.WriteLine(comment.Row);
            Console.WriteLine(comment.Column);
        }
    }

    if (root.InspectionPackage.DigitalSignatures != null)
    {
        foreach (var signature in root.InspectionPackage.DigitalSignatures)
        {
            Console.WriteLine(signature.CertificateSubject);
            Console.WriteLine(signature.Comments);
            Console.WriteLine(signature.SignTime);

            // ...
        }
    }

    if (root.InspectionPackage.HiddenSheets != null)
    {
        foreach (var sheet in root.InspectionPackage.HiddenSheets)
        {
            Console.WriteLine(sheet.Name);
            Console.WriteLine(sheet.Number);
        }
    }
}
```
{{< /tab >}}
{{< tab "input.xls" >}}
{{< tab-text >}}
`input.xls` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-spreadsheets/input.xls) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "spreadsheet-read-inspection-properties.txt" >}}  
```text
Amara Osei
Ties to the management accounts for December.
1
7
5
Workings
3
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-spreadsheets/SpreadsheetReadInspectionProperties/spreadsheet-read-inspection-properties.txt)
{{< /tab >}}
{{< /tabs >}}

## Updating built-in metadata properties

Updating any built-in document properties is as simple as getting them. The following code sample demonstrates how to update built-in metadata properties in a spreadsheet.


{{< tabs "spreadsheet-update-built-in-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Document;
// ...

using (Metadata metadata = new Metadata("input.xlsx"))
{
    var root = metadata.GetRootPackage<SpreadsheetRootPackage>();

    root.DocumentProperties.Author = "test author";
    root.DocumentProperties.CreatedTime = DateTime.Now;
    root.DocumentProperties.Company = "GroupDocs";
    root.DocumentProperties.Category = "test category";
    root.DocumentProperties.Keywords = "metadata, built-in, update";

    // ...

    metadata.Save("./output.xlsx");
}
```
{{< /tab >}}
{{< tab "input.xlsx" >}}
{{< tab-text >}}
`input.xlsx` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-spreadsheets/input.xlsx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.xlsx" >}}  
```text
Binary file (XLSX, 17 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-spreadsheets/SpreadsheetUpdateBuiltInProperties/output.xlsx)
{{< /tab >}}
{{< /tabs >}}

## Adding or updating custom metadata properties

The GroupDocs.Metadata API also allows adding and updating custom metadata properties (including content type properties) in a spreadsheet. Please check the code sample below.


{{< tabs "spreadsheet-update-custom-properties" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Document;
// ...

using (Metadata metadata = new Metadata("input.xls"))
{
    var root = metadata.GetRootPackage<SpreadsheetRootPackage>();

    root.DocumentProperties.Set("customProperty1", "some value");
    root.DocumentProperties.Set("customProperty2", 7);

    // Set a content type property
    root.DocumentProperties.ContentTypeProperties.Set("customContentTypeProperty", "custom value");

    metadata.Save("./output.xls");
}
```
{{< /tab >}}
{{< tab "input.xls" >}}
{{< tab-text >}}
`input.xls` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-spreadsheets/input.xls) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.xls" >}}  
```text
Binary file (XLS, 17 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-spreadsheets/SpreadsheetUpdateCustomProperties/output.xls)
{{< /tab >}}
{{< /tabs >}}

## Updating inspection properties

When you inspect a spreadsheet GroupDocs.Metadata for .NET forms a metadata package containing the extracted information. The package class also provides some basic methods that allow removing the extracted properties. The following code sample demonstrates how to remove the inspection properties in a spreadsheet.


{{< tabs "spreadsheet-update-inspection-properties" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Document;
// ...

using (Metadata metadata = new Metadata("input.xlsx"))
{
    var root = metadata.GetRootPackage<SpreadsheetRootPackage>();

    root.InspectionPackage.ClearComments();
    root.InspectionPackage.ClearDigitalSignatures();
    root.InspectionPackage.ClearHiddenSheets();

    metadata.Save("./output.xlsx");
}
```
{{< /tab >}}
{{< tab "input.xlsx" >}}
{{< tab-text >}}
`input.xlsx` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-spreadsheets/input.xlsx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.xlsx" >}}  
```text
Binary file (XLSX, 15 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-spreadsheets/SpreadsheetUpdateInspectionProperties/output.xlsx)
{{< /tab >}}
{{< /tabs >}}

## More resources
### GitHub examples
You may easily run the code above and see the feature in action in our GitHub examples:
*   [GroupDocs.Metadata for .NET examples](https://github.com/groupdocs-metadata/GroupDocs.Metadata-for-.NET)    
*   [GroupDocs.Metadata for Java examples](https://github.com/groupdocs-metadata/GroupDocs.Metadata-for-Java)    

### Excel metadata management demo App
The [Excel Metadata Editing](https://products.groupdocs.app/metadata/xlsx) app is available to view and edit metadata of Excel spreadsheets (XLS, XLSX, and more), including author, title, company, keywords, and other document properties.
