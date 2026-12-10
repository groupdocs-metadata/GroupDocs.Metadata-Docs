---
id: working-with-iptc-iim-metadata
url: metadata/net/working-with-iptc-iim-metadata
title: Working with IPTC IIM metadata
weight: 2
description: "This article shows how to access IPTC metadata in a file of any supported format."
keywords: 
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
## What is IPTC IIM?

The IPTC Information Interchange Model (IIM) is a set of metadata properties that can be applied to text, images, and other media types. The standard also defines a complex data structure that is utilized to store the properties. The IPTC IIM was developed by the International Press Telecommunications Council (IPTC) to expedite the international exchange of news among newspapers and news agencies. But nowadays it's commonly used by amateur and commercial photographers. The standard is supported by many image creation and manipulation programs. IPTC IIM metadata can be embedded into a variety of image formats such as JPEG, TIFF, etc.

{{< alert style="info" >}}For more information on the IPTC IIM standard please refer to https://www.iptc.org/std/IIM/4.2/specification/IIMV4.2.pdf.{{< /alert >}}

## Reading basic IPTC IIM properties

To access IPTC metadata in a file of any supported format, GroupDocs.Metadata provides the [IIptc.IptcPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.iptc/iiptc/properties/iptcpackage) property. The following are the steps to read IPTC metadata:

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a file that contains IPTC metadata
2.  Extract the IPTC metadata package using the [IIptc.IptcPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.iptc/iiptc/properties/iptcpackage) property
3.  Read properties of the [IptcApplicationRecord](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.iptc/iptcapplicationrecord) and [IptcEnvelopeRecord](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.iptc/iptcenveloperecord) class instances

The following code snippet gets IPTC properties of a JPEG image and displays them on the screen. 


{{< tabs "read-basic-iptc-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Standards.Iptc;
// ...

using (Metadata metadata = new Metadata("iptc.jpg"))
{
    IIptc root = metadata.GetRootPackage() as IIptc;
    if (root != null && root.IptcPackage != null)
    {
        if (root.IptcPackage.EnvelopeRecord != null)
        {
            Console.WriteLine(root.IptcPackage.EnvelopeRecord.DateSent);
            Console.WriteLine(root.IptcPackage.EnvelopeRecord.Destination);
            Console.WriteLine(root.IptcPackage.EnvelopeRecord.FileFormat);
            Console.WriteLine(root.IptcPackage.EnvelopeRecord.FileFormatVersion);

            // ...
        }

        if (root.IptcPackage.ApplicationRecord != null)
        {
            Console.WriteLine(root.IptcPackage.ApplicationRecord.Headline);
            Console.WriteLine(root.IptcPackage.ApplicationRecord.ByLine);
            Console.WriteLine(root.IptcPackage.ApplicationRecord.ByLineTitle);
            Console.WriteLine(root.IptcPackage.ApplicationRecord.CaptionAbstract);
            Console.WriteLine(root.IptcPackage.ApplicationRecord.City);
            Console.WriteLine(root.IptcPackage.ApplicationRecord.DateCreated);
            Console.WriteLine(root.IptcPackage.ApplicationRecord.ReleaseDate);

            // ...
        }
    }
}
```
{{< /tab >}}
{{< tab "iptc.jpg" >}}
{{< tab-text >}}
`iptc.jpg` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-iptc-iim-metadata/iptc.jpg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "read-basic-iptc-properties.txt" >}}  
```text
12/16/2026 12:00:00 AM
Port Ellery Times picture desk
11
2
North Pier opens
Noor Haddad
Communications lead
Produce crates ready for the first trucks at North Pier on opening day
Port Ellery
12/1/2026 12:00:00 AM
[TRUNCATED]
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-iptc-iim-metadata/ReadBasicIptcProperties/read-basic-iptc-properties.txt)
{{< /tab >}}
{{< /tabs >}}

## Reading all IPTC IIM datasets

In some cases, it's necessary to read all IPTC datasets (metadata properties) from a file, including custom ones. To achieve this the GroupDocs.Metadata API provides direct access to the IPTC datasets extracted from a file.

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a file that contains IPTC metadata
2.  Extract the IPTC metadata package using the [IIptc.IptcPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.iptc/iiptc/properties/iptcpackage) property
3.  Iterate through all IPTC datasets


{{< tabs "read-iptc-data-sets" >}}
{{< tab "C#" >}}
```csharp
using System;
using System.Linq;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Common;
using GroupDocs.Metadata.Standards.Iptc;
// ...

using (Metadata metadata = new Metadata("iptc.psd"))
{
    IIptc root = metadata.GetRootPackage() as IIptc;
    if (root != null && root.IptcPackage != null)
    {
        foreach (var dataSet in root.IptcPackage.ToDataSetList())
        {
            Console.WriteLine(dataSet.RecordNumber);
            Console.WriteLine(dataSet.DataSetNumber);
            Console.WriteLine(dataSet.AlternativeName);
            if (dataSet.Value.Type == MetadataPropertyType.PropertyValueArray)
            {
                foreach (var value in dataSet.Value.ToArray<PropertyValue>())
                {
                    Console.Write("{0}, ", value);
                }
                Console.WriteLine();
            }
            else
            {
                Console.WriteLine(Show(dataSet.Value));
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
{{< tab "iptc.psd" >}}
{{< tab-text >}}
`iptc.psd` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-iptc-iim-metadata/iptc.psd) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "read-iptc-data-sets.txt" >}}  
```text
1
0
ModelVersion
4
1
90
CodedCharacterSet
1B-25-47
1
5
[TRUNCATED]
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-iptc-iim-metadata/ReadIptcDataSets/read-iptc-data-sets.txt)
{{< /tab >}}
{{< /tabs >}}

## Updating IPTC IIM properties

The GroupDocs.Metadata API facilitates the user to update IPTC metadata in a convenient way - using the [IptcRecordSet](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.iptc/iptcrecordset) class properties. Follow the below steps to update IPTC metadata in a file of any supported format.

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a file that contains IPTC metadata
2.  Extract the IPTC metadata package using the [IIptc.IptcPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.iptc/iiptc/properties/iptcpackage) property
3.  Assign values to desired IPTC properties
4.  [Save]({{< ref "metadata/net/developer-guide/advanced-usage/saving-files/_index.md" >}}) the changes


{{< tabs "update-iptc-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Standards.Iptc;
// ...

using (Metadata metadata = new Metadata("input.jpg"))
{
    IIptc root = metadata.GetRootPackage() as IIptc;
    if (root != null)
    {
        // Set the IPTC package if it's missing
        if (root.IptcPackage == null)
        {
            root.IptcPackage = new IptcRecordSet();
        }

        if (root.IptcPackage.EnvelopeRecord == null)
        {
            root.IptcPackage.EnvelopeRecord = new IptcEnvelopeRecord();
        }
        root.IptcPackage.EnvelopeRecord.DateSent = DateTime.Now;
        root.IptcPackage.EnvelopeRecord.ProductID = Guid.NewGuid().ToString();

        // ...

        if (root.IptcPackage.ApplicationRecord == null)
        {
            root.IptcPackage.ApplicationRecord = new IptcApplicationRecord();
        }
        root.IptcPackage.ApplicationRecord.ByLine = "GroupDocs";
        root.IptcPackage.ApplicationRecord.Headline = "test";
        root.IptcPackage.ApplicationRecord.ByLineTitle = "code sample";
        root.IptcPackage.ApplicationRecord.ReleaseDate = DateTime.Today;

        // ...

        metadata.Save("./output.jpg");
    }
}
```
{{< /tab >}}
{{< tab "input.jpg" >}}
{{< tab-text >}}
`input.jpg` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-iptc-iim-metadata/input.jpg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.jpg" >}}  
```text
Binary file (JPG, 62 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-iptc-iim-metadata/UpdateIptcProperties/output.jpg)
{{< /tab >}}
{{< /tabs >}}

## Adding or updating custom IPTC IIM datasets

The GroupDocs.Metadata API allows adding or updating custom datasets in an IPTC package.

1.  [Load]({{< ref "metadata/net/developer-guide/advanced-usage/loading-files/_index.md" >}}) a file that contains IPTC metadata
2.  Extract the IPTC metadata package using the [IIptc.IptcPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.iptc/iiptc/properties/iptcpackage) property
3.  Set the IPTC package if it's missing
4.  Add any number of custom datasets to the package (Please see the [IptcDataSet](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.iptc/iptcdataset) class for more information)
5.  [Save]({{< ref "metadata/net/developer-guide/advanced-usage/saving-files/_index.md" >}}) the changes


{{< tabs "set-custom-iptc-data-set" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Metadata;
using GroupDocs.Metadata.Standards.Iptc;
// ...

using (Metadata metadata = new Metadata("iptc.psd"))
{
    IIptc root = metadata.GetRootPackage() as IIptc;
    if (root != null)
    {
        // Set the IPTC package if it's missing
        if (root.IptcPackage == null)
        {
            root.IptcPackage = new IptcRecordSet();
        }

        // Add a know property using the DataSet API
        root.IptcPackage.Set(new IptcDataSet((byte)IptcRecordType.ApplicationRecord, (byte)IptcApplicationRecordDataSet.BylineTitle, "test code sample"));

        // Add a custom IPTC DataSet
        root.IptcPackage.Set(new IptcDataSet(255, 255, new byte[] { 1, 2, 3 }));

        metadata.Save("./output.psd");
    }
}
```
{{< /tab >}}
{{< tab "iptc.psd" >}}
{{< tab-text >}}
`iptc.psd` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-iptc-iim-metadata/iptc.psd) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.psd" >}}  
```text
Binary file (PSD, 262 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-iptc-iim-metadata/SetCustomIptcDataSet/output.psd)
{{< /tab >}}
{{< /tabs >}}

## Adding repeatable IPTC IIM datasets

According to the [IPTC IIM specification](https://www.iptc.org/std/IIM/4.2/specification/IIMV4.2.pdf) some datasets can be added to a record multiple times. The code snippet below demonstrates how to add a repeatable dataset to a record.


{{< tabs "add-repeatable-iptc-data-set" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Common;
using GroupDocs.Metadata.Standards.Iptc;
// ...

using (Metadata metadata = new Metadata("iptc.psd"))
{
    IIptc root = (IIptc)metadata.GetRootPackage();
    // Set the IPTC package if it's missing
    if (root.IptcPackage == null)
    {
        root.IptcPackage = new IptcRecordSet();
    }
    root.IptcPackage.Add(new IptcDataSet((byte)IptcRecordType.ApplicationRecord, (byte)IptcApplicationRecordDataSet.Keywords, "keyword 1"));
    root.IptcPackage.Add(new IptcDataSet((byte)IptcRecordType.ApplicationRecord, (byte)IptcApplicationRecordDataSet.Keywords, "keyword 2"));
    root.IptcPackage.Add(new IptcDataSet((byte)IptcRecordType.ApplicationRecord, (byte)IptcApplicationRecordDataSet.Keywords, "keyword 3"));
    metadata.Save("./output.psd");
}

// Check the output file
using (Metadata metadata = new Metadata("./output.psd"))
{
    IIptc saved = (IIptc)metadata.GetRootPackage();
    var keywordsProperty = saved.IptcPackage.ApplicationRecord[(byte)IptcApplicationRecordDataSet.Keywords];
    foreach (var value in keywordsProperty.Value.ToArray<PropertyValue>())
    {
        Console.WriteLine(value);
    }
}
```
{{< /tab >}}
{{< tab "iptc.psd" >}}
{{< tab-text >}}
`iptc.psd` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-iptc-iim-metadata/iptc.psd) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.psd" >}}  
```text
Binary file (PSD, 262 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-iptc-iim-metadata/AddRepeatableIptcDataSet/output.psd)
{{< /tab >}}
{{< /tabs >}}

## Removing IPTC IIM metadata

To remove the IPTC package from a file just assign null to the [IIptc.IptcPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.standards.iptc/iiptc/properties/iptcpackage) property. The code sample below shows how to remove IPTC metadata from a file.


{{< tabs "remove-iptc-metadata" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Metadata;
using GroupDocs.Metadata.Standards.Iptc;
// ...

using (Metadata metadata = new Metadata("iptc.jpg"))
{
    IIptc root = metadata.GetRootPackage() as IIptc;
    if (root != null)
    {
        root.IptcPackage = null;
        metadata.Save("./output.jpg");
    }
}
```
{{< /tab >}}
{{< tab "iptc.jpg" >}}
{{< tab-text >}}
`iptc.jpg` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-iptc-iim-metadata/iptc.jpg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.jpg" >}}  
```text
Binary file (JPG, 82 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/working-with-metadata-standards/working-with-iptc-iim-metadata/RemoveIptcMetadata/output.jpg)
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