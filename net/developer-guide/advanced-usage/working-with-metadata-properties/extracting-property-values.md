---
id: extracting-property-values
url: metadata/net/extracting-property-values
title: Extracting property values
weight: 2
description: "This article shows knowledge about The most common way to get the metadata property value is to check its type and convert it to the appropriate platform-specific type."
keywords: 
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
The most common way to get the metadata property value is to check its type and convert it to the appropriate platform-specific type.


{{< tabs "extract-using-type" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Common;
// ...

using (Metadata metadata = new Metadata("input.docx"))
{
    // Fetch all metadata properties from the file
    var properties = metadata.FindProperties(p => true);
    foreach (var property in properties)
    {
        // Process string and DateTime properties only
        if (property.Value.Type == MetadataPropertyType.String)
        {
            Console.Write(property.Value.ToClass<string>());
        }
        else if (property.Value.Type == MetadataPropertyType.DateTime)
        {
            Console.Write(property.Value.ToStruct(DateTime.MinValue));
        }
    }
}
```
{{< /tab >}}
{{< tab "input.docx" >}}
{{< tab-text >}}
`input.docx` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/working-with-metadata-properties/extracting-property-values/input.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "extract-using-type.txt" >}}  
```text
application/vnd.openxmlformats-officedocument.wordprocessingml.document.docxLena ParkContractsSent to Northwind for signature on 9 December 2026Harbor Lane ProvisionsFinal draft11/25/2026 10:00:00 AMsupply agreement; coffee; 2027; NorthwindAmara Osei12/9/2026 11:00:00 AMGrace HollowayMicrosoft Office WordSupply of roasted and green coffee to North Pier, 2027Normal.dotSupply agreement 2027HL-2027-01411/30/2027 12:00:00 AMFinal draftAlex ChenSupply agreement 2027Supply of roasted and green coffee 
[TRUNCATED]
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/working-with-metadata-properties/extracting-property-values/ExtractUsingType/extract-using-type.txt)
{{< /tab >}}
{{< /tabs >}}

But if it's necessary to process all supported types of values you may find the alternative way more convenient.


{{< tabs "extract-using-acceptor" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Common;
// ...

using (Metadata metadata = new Metadata("input.docx"))
{
    // Fetch all metadata properties
    var properties = metadata.FindProperties(p => true);

    var valueAcceptor = new CustomValueAcceptor();
    foreach (var property in properties)
    {
        // Extract the property value using a custom acceptor
        property.Value.AcceptValue(valueAcceptor);
    }
}

class CustomValueAcceptor : ValueAcceptor
{
    protected override void AcceptNull()
    {
        Console.WriteLine("Null value extracted");
    }

    protected override void Accept(string value)
    {
        Console.WriteLine("String value extracted: {0}", value);
    }

    protected override void Accept(bool value)
    {
        Console.WriteLine("Boolean value extracted: {0}", value);
    }

    protected override void Accept(DateTime value)
    {
        Console.WriteLine("DateTime value extracted: {0}", value);
    }

    protected override void Accept(TimeSpan value)
    {
        Console.WriteLine("TimeSpan value extracted: {0}", value);
    }

    protected override void Accept(int value)
    {
        Console.WriteLine("Integer value extracted: {0}", value);
    }

    protected override void Accept(long value)
    {
        Console.WriteLine("Long value extracted: {0}", value);
    }

    protected override void Accept(double value)
    {
        Console.WriteLine("Double value extracted: {0}", value);
    }

    protected override void Accept(string[] value)
    {
        Console.WriteLine("String array extracted: {0}", value?.Length ?? 0);
    }

    protected override void Accept(byte[] value)
    {
        Console.WriteLine("Byte array extracted: {0}", value?.Length ?? 0);
    }

    protected override void Accept(double[] value)
    {
        Console.WriteLine("Double array extracted: {0}", value?.Length ?? 0);
    }

    protected override void Accept(int[] value)
    {
        Console.WriteLine("Integer array extracted: {0}", value?.Length ?? 0);
    }

    protected override void Accept(long[] value)
    {
        Console.WriteLine("Long array extracted: {0}", value?.Length ?? 0);
    }

    protected override void Accept(MetadataPackage value)
    {
        Console.WriteLine("Metadata package value extracted: {0}", value);
    }

    protected override void Accept(MetadataPackage[] value)
    {
        Console.WriteLine("Metadata package array extracted: {0}", value?.Length ?? 0);
    }

    protected override void Accept(Guid value)
    {
        Console.WriteLine("Guid value extracted: {0}", value);
    }

    protected override void Accept(PropertyValue[] value)
    {
        Console.WriteLine("Property value array extracted: {0}", value?.Length ?? 0);
    }

    protected override void Accept(object value)
    {
        Console.WriteLine("Value of another type extracted: {0}", value);
    }
}
```
{{< /tab >}}
{{< tab "input.docx" >}}
{{< tab-text >}}
`input.docx` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/working-with-metadata-properties/extracting-property-values/input.docx) to download it.
{{< /tab-text >}}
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