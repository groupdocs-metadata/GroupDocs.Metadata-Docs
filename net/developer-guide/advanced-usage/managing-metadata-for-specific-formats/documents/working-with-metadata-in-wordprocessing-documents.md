---
id: working-with-metadata-in-wordprocessing-documents
url: metadata/net/working-with-metadata-in-wordprocessing-documents
title: Working with metadata in WordProcessing documents
weight: 1
description: ""
keywords: 
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
GroupDocs.Metadata for .NET provides functionality that allows working with different kinds of WordProcessing documents such as DOC, DOCX, ODT, etc. For the full list of supported document formats please refer to [Supported Document Formats]({{< ref "metadata/net/getting-started/supported-document-formats.md" >}}).

## Detecting the exact type of a document

The following sample of code will help you to detect the exact type of a loaded document and extract some additional file format information.

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a WordProcessing document
2.  Extract the root metadata package
3.  Use the [FileType](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.document/wordprocessingrootpackage/properties/filetype) property to obtain file format information


{{< tabs "word-processing-read-file-format-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Document;
// ...

using (Metadata metadata = new Metadata("input.doc"))
{
    var root = metadata.GetRootPackage<WordProcessingRootPackage>();

    Console.WriteLine(root.FileType.FileFormat);
    Console.WriteLine(root.FileType.WordProcessingFormat);
    Console.WriteLine(root.FileType.MimeType);
    Console.WriteLine(root.FileType.Extension);
}
```
{{< /tab >}}
{{< tab "input.doc" >}}
{{< tab-text >}}
`input.doc` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-wordprocessing-documents/input.doc) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "word-processing-read-file-format-properties.txt" >}}  
```text
WordProcessing
Doc
application/msword
.doc
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-wordprocessing-documents/WordProcessingReadFileFormatProperties/word-processing-read-file-format-properties.txt)
{{< /tab >}}
{{< /tabs >}}

## Reading built-in metadata properties

To access built-in metadata of a WordProcessing document, please use the [DocumentProperties](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.document.documentrootpackage/1/properties/documentproperties) property defined in the [DocumentRootPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.document.documentrootpackage/1) class.

The following code snippet extracts built-in metadata properties and displays them on the screen.


{{< tabs "word-processing-read-built-in-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Document;
// ...

using (Metadata metadata = new Metadata("input.docx"))
{
    var root = metadata.GetRootPackage<WordProcessingRootPackage>();

    Console.WriteLine(root.DocumentProperties.Author);
    Console.WriteLine(root.DocumentProperties.CreatedTime);
    Console.WriteLine(root.DocumentProperties.Company);
    Console.WriteLine(root.DocumentProperties.Category);
    Console.WriteLine(root.DocumentProperties.Keywords);

    // ...
}
```
{{< /tab >}}
{{< tab "input.docx" >}}
{{< tab-text >}}
`input.docx` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-wordprocessing-documents/input.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "word-processing-read-built-in-properties.txt" >}}  
```text
Lena Park
11/25/2026 10:00:00 AM
Harbor Lane Provisions
Contracts
supply agreement; coffee; 2027; Northwind
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-wordprocessing-documents/WordProcessingReadBuiltInProperties/word-processing-read-built-in-properties.txt)
{{< /tab >}}
{{< /tabs >}}

## Reading custom metadata properties

If you need to extract custom metadata properties of a WordProcessing document please follow the code sample below.


{{< tabs "word-processing-read-custom-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using System.Linq;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Document;
using GroupDocs.Metadata.Tagging;
// ...

using (Metadata metadata = new Metadata("input.doc"))
{
    var root = metadata.GetRootPackage<WordProcessingRootPackage>();
    var customProperties = root.DocumentProperties.FindProperties(p => !p.Tags.Contains(Tags.Document.BuiltIn));

    foreach (var property in customProperties)
    {
        Console.WriteLine("{0} = {1}", property.Name, property.Value);
    }
}
```
{{< /tab >}}
{{< tab "input.doc" >}}
{{< tab-text >}}
`input.doc` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-wordprocessing-documents/input.doc) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "word-processing-read-custom-properties.txt" >}}  
```text
Approved = True
Department = Warehouse
Edition = 2
Effective date = 12/01/2026 00:00:00
Training hours = 7.5
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-wordprocessing-documents/WordProcessingReadCustomProperties/word-processing-read-custom-properties.txt)
{{< /tab >}}
{{< /tabs >}}

As you can see the code sample uses the GroupDocs.Metadata search engine to retrieve all properties that are not marked with the BuiltIn tag. Since we call the [FindProperties](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.common/metadatapackage/methods/findproperties) method for a certain metadata package (instance of the [WordProcessingPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.document/wordprocessingpackage) class), the search result will contain only metadata properties that are specific for WordProcessing documents. 

## Inspecting WordProcessing documents

The inspection feature that is introduced in this section doesn't work with metadata directly but extracts some useful pieces of information that can be considered as metadata under some circumstances. For example, you may want to obtain information about digital signatures associated with a document, extract user comments from the document content, obtain pieces of hidden text, work with document revisions, etc. Please follow the example below to learn how to do that.

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a WordProcessing document
2.  Extract the root metadata package
3.  Use the [InspectionPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.document/wordprocessingrootpackage/properties/inspectionpackage) property to inspect the document


{{< tabs "word-processing-read-inspection-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Document;
// ...

using (Metadata metadata = new Metadata("input.docx"))
{
    var root = metadata.GetRootPackage<WordProcessingRootPackage>();
    if (root.InspectionPackage.Comments != null)
    {
        foreach (var comment in root.InspectionPackage.Comments)
        {
            Console.WriteLine(comment.Author);
            Console.WriteLine(comment.CreatedDate);
            Console.WriteLine(comment.Text);
            // ...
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

    if (root.InspectionPackage.Fields != null)
    {
        foreach (var field in root.InspectionPackage.Fields)
        {
            Console.WriteLine(field.Code);
            Console.WriteLine(field.Result);
        }
    }

    if (root.InspectionPackage.HiddenText != null)
    {
        foreach (var textFragment in root.InspectionPackage.HiddenText)
        {
            Console.WriteLine(textFragment);
        }
    }

    if (root.InspectionPackage.Revisions != null)
    {
        foreach (var revision in root.InspectionPackage.Revisions)
        {
            Console.WriteLine(revision.Author);
            Console.WriteLine(revision.DateTime);
            Console.WriteLine(revision.RevisionType);
        }
    }
}
```
{{< /tab >}}
{{< tab "input.docx" >}}
{{< tab-text >}}
`input.docx` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-wordprocessing-documents/input.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "word-processing-read-inspection-properties.txt" >}}  
```text
Amara Osei
12/8/2026 3:00:00 PM
Prices agreed with Alex Chen on 4 December.
Amara Osei
12/8/2026 4:00:00 PM
Deletion
Amara Osei
12/8/2026 4:00:00 PM
Insertion
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-wordprocessing-documents/WordProcessingReadInspectionProperties/word-processing-read-inspection-properties.txt)
{{< /tab >}}
{{< /tabs >}}

## Reading document statistics

Most office applications are able to display simple text statistics for loaded documents. It can be an estimated word count, page count, character count, etc. The GroupDocs.Metadata API provides similar functionality for some document formats. The following code sample demonstrates how to obtain the text statistics for a WordProcessing document.


{{< tabs "word-processing-read-document-statistics" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Document;
// ...

using (Metadata metadata = new Metadata("input.docx"))
{
    var root = metadata.GetRootPackage<WordProcessingRootPackage>();

    Console.WriteLine(root.DocumentStatistics.CharacterCount);
    Console.WriteLine(root.DocumentStatistics.PageCount);
    Console.WriteLine(root.DocumentStatistics.WordCount);
}
```
{{< /tab >}}
{{< tab "input.docx" >}}
{{< tab-text >}}
`input.docx` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-wordprocessing-documents/input.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "word-processing-read-document-statistics.txt" >}}  
```text
0
1
0
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-wordprocessing-documents/WordProcessingReadDocumentStatistics/word-processing-read-document-statistics.txt)
{{< /tab >}}
{{< /tabs >}}

## Reading dublin core metadata

Dublin Core metadata is a set of certain metadata properties that are intended to describe various digital resources. Please find more information on the Dublin Core standard at [https://en.wikipedia.org/wiki/Dublin\_Core](https://en.wikipedia.org/wiki/Dublin_Core). The code sample below shows how to extract Dublin Core metadata from a WordProcessing document using the GroupDocs.Metadata API.


{{< tabs "word-processing-read-dublin-core-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Document;
// ...

using (Metadata metadata = new Metadata("input.docx"))
{
    var root = metadata.GetRootPackage<WordProcessingRootPackage>();

    if (root.DublinCorePackage != null)
    {
        Console.WriteLine(root.DublinCorePackage.Format);
        Console.WriteLine(root.DublinCorePackage.Contributor);
        Console.WriteLine(root.DublinCorePackage.Coverage);
        Console.WriteLine(root.DublinCorePackage.Creator);
        Console.WriteLine(root.DublinCorePackage.Source);
        Console.WriteLine(root.DublinCorePackage.Description);

        // ...
    }
}
```
{{< /tab >}}
{{< tab "input.docx" >}}
{{< tab-text >}}
`input.docx` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-wordprocessing-documents/input.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "word-processing-read-dublin-core-properties.txt" >}}  
```text
Lena Park

Sent to Northwind for signature on 9 December 2026
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-wordprocessing-documents/WordProcessingReadDublinCoreProperties/word-processing-read-dublin-core-properties.txt)
{{< /tab >}}
{{< /tabs >}}

Please see the the [DublinCorePackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.dublincore/dublincorepackage) class to get more information on supported Dublin Core metadata properties.

## Updating built-in metadata properties

Updating any built-in document properties is as simple as getting them. The following code sample demonstrates how to update built-in metadata properties in a WordProcessing document.


{{< tabs "word-processing-update-built-in-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Document;
// ...

using (Metadata metadata = new Metadata("input.doc"))
{
    var root = metadata.GetRootPackage<WordProcessingRootPackage>();

    root.DocumentProperties.Author = "test author";
    root.DocumentProperties.CreatedTime = DateTime.Now;
    root.DocumentProperties.Company = "GroupDocs";
    root.DocumentProperties.Category = "test category";
    root.DocumentProperties.Keywords = "metadata, built-in, update";

    // ...

    metadata.Save("./output.doc");
}
```
{{< /tab >}}
{{< tab "input.doc" >}}
{{< tab-text >}}
`input.doc` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-wordprocessing-documents/input.doc) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.doc" >}}  
```text
Binary file (DOC, 13 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-wordprocessing-documents/WordProcessingUpdateBuiltInProperties/output.doc)
{{< /tab >}}
{{< /tabs >}}

## Adding or updating custom metadata properties

The GroupDocs.Metadata API also allows adding and updating custom metadata properties in a WordProcessing document. Please check the code sample below.


{{< tabs "word-processing-update-custom-properties" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Document;
// ...

using (Metadata metadata = new Metadata("input.docx"))
{
    var root = metadata.GetRootPackage<WordProcessingRootPackage>();

    root.DocumentProperties.Set("customProperty1", "some value");
    root.DocumentProperties.Set("customProperty2", 7);

    metadata.Save("./output.docx");
}
```
{{< /tab >}}
{{< tab "input.docx" >}}
{{< tab-text >}}
`input.docx` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-wordprocessing-documents/input.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.docx" >}}  
```text
Binary file (DOCX, 10 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-wordprocessing-documents/WordProcessingUpdateCustomProperties/output.docx)
{{< /tab >}}
{{< /tabs >}}

## Updating inspection properties

When you inspect a document GroupDocs.Metadata for .NET forms a metadata package containing the extracted information. The package class also provides some basic methods that allow updating (or removing) the extracted properties. The following code sample demonstrates how to remove/update the inspection properties in a WordProcessing document.


{{< tabs "word-processing-update-inspection-properties" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Document;
// ...

using (Metadata metadata = new Metadata("input.doc"))
{
    var root = metadata.GetRootPackage<WordProcessingRootPackage>();

    root.InspectionPackage.ClearComments();
    root.InspectionPackage.AcceptAllRevisions();
    root.InspectionPackage.ClearFields();
    root.InspectionPackage.ClearHiddenText();

    metadata.Save("./output.doc");
}
```
{{< /tab >}}
{{< tab "input.doc" >}}
{{< tab-text >}}
`input.doc` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-wordprocessing-documents/input.doc) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.doc" >}}  
```text
Binary file (DOC, 13 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-wordprocessing-documents/WordProcessingUpdateInspectionProperties/output.doc)
{{< /tab >}}
{{< /tabs >}}

## Updating document statistics

The document statistics described in [this section]({{< ref "metadata/net/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-wordprocessing-documents.md" >}}) are not only calculated for WordProcessing documents, they can also be saved in the native metadata package with regular metadata properties. The following code sample demonstrates how to achieve this.


{{< tabs "word-processing-update-document-statistics" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Document;
// ...

using (Metadata metadata = new Metadata("input.doc"))
{
    var root = metadata.GetRootPackage<WordProcessingRootPackage>();

    root.UpdateDocumentStatistics();

    metadata.Save("./output.doc");
}
```
{{< /tab >}}
{{< tab "input.doc" >}}
{{< tab-text >}}
`input.doc` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-wordprocessing-documents/input.doc) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.doc" >}}  
```text
Binary file (DOC, 13 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/documents/working-with-metadata-in-wordprocessing-documents/WordProcessingUpdateDocumentStatistics/output.doc)
{{< /tab >}}
{{< /tabs >}}

## More resources
### GitHub examples
You may easily run the code above and see the feature in action in our GitHub examples:
*   [GroupDocs.Metadata for .NET examples](https://github.com/groupdocs-metadata/GroupDocs.Metadata-for-.NET)    
*   [GroupDocs.Metadata for Java examples](https://github.com/groupdocs-metadata/GroupDocs.Metadata-for-Java)    

### Word metadata management demo App
The [Word Metadata Editing](https://products.groupdocs.app/metadata/docx) app is available to view and edit metadata of Word documents (DOC, DOCX, and more), including author, title, subject, keywords, and other document properties.
