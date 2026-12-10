---
id: working-with-saved-emails
url: metadata/net/working-with-saved-emails
title: Working with saved Emails
weight: 5
description: ""
keywords: 
productName: GroupDocs.Metadata for .NET
hideChildren: False
---
GroupDocs.Metadata for .NET provides functionality that allows handling the most popular email message formats: EML and MSG. The following are some commonly used scenarios of working with the message content and metadata.

## Reading EML message metadata

The EML message format is used by many email clients including Novell GroupWise, Microsoft Outlook Express, Lotus notes, Windows Mail, Mozilla Thunderbird, and Postbox. The files contain the email contents as plain text in MIME format, containing the email header and body, including attachments in one or more of several formats. The code sample below demonstrates how to extract metadata from an EML message.


{{< tabs "eml-read-native-metadata-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Email;
// ...

using (Metadata metadata = new Metadata("input.eml"))
{
    var root = metadata.GetRootPackage<EmlRootPackage>();

    Console.WriteLine(root.EmailPackage.SenderEmailAddress);
    Console.WriteLine(root.EmailPackage.Subject);

    foreach (string recipient in root.EmailPackage.Recipients)
    {
        Console.WriteLine(recipient);
    }

    foreach (var attachment in root.EmailPackage.Attachments)
    {
        Console.WriteLine(attachment.Name);
    }

    foreach (var header in root.EmailPackage.Headers)
    {
        Console.WriteLine("{0} = {1}", header.Name, header.Value);
    }

    // ...
}
```
{{< /tab >}}
{{< tab "input.eml" >}}
{{< tab-text >}}
`input.eml` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/other/working-with-saved-emails/input.eml) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "eml-read-native-metadata-properties.txt" >}}  
```text
noor.haddad@harborlane.example
Press kit: North Pier distribution centre opens
leah.morgan@portellerytimes.example
press-release.pdf
opening-photo.jpg
X-Unsent = 1
From = "Noor Haddad" <noor.haddad@harborlane.example>
Subject = Press kit: North Pier distribution centre opens
Date = Wed, 16 Dec 2026 09:00:00 +0000
Message-ID = <press-kit-20261216.0900@harborlane.example>
[TRUNCATED]
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/other/working-with-saved-emails/EmlReadNativeMetadataProperties/eml-read-native-metadata-properties.txt)
{{< /tab >}}
{{< /tabs >}}

## Reading MSG metadata

MSG files are usually created by the Microsoft Outlook email client. The MSG format is used to represent individual email messages, appointments, contacts, tasks, and so on in the file system. The following code snippet shows how to read most common properties of an email message stored as an MSG file.


{{< tabs "msg-read-native-metadata-properties" >}}
{{< tab "C#" >}}
```csharp
using System;
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Email;
// ...

using (Metadata metadata = new Metadata("input.msg"))
{
    var root = metadata.GetRootPackage<MsgRootPackage>();

    Console.WriteLine(root.EmailPackage.SenderEmailAddress);
    Console.WriteLine(root.EmailPackage.Subject);

    foreach (string recipient in root.EmailPackage.Recipients)
    {
        Console.WriteLine(recipient);
    }

    foreach (var attachment in root.EmailPackage.Attachments)
    {
        Console.WriteLine(attachment.Name);
    }

    foreach (var header in root.EmailPackage.Headers)
    {
        Console.WriteLine("{0} = {1}", header.Name, header.Value);
    }

    Console.WriteLine(root.EmailPackage.Body);
    Console.WriteLine(root.EmailPackage.DeliveryTime);

    // ...
}
```
{{< /tab >}}
{{< tab "input.msg" >}}
{{< tab-text >}}
`input.msg` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/other/working-with-saved-emails/input.msg) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "msg-read-native-metadata-properties.txt" >}}  
```text
noor.haddad@harborlane.example
Press kit: North Pier distribution centre opens
leah.morgan@portellerytimes.example
press-release.pdf
opening-photo.jpg
X-Unsent = 1
From = "Noor Haddad" <noor.haddad@harborlane.example>
Subject = Press kit: North Pier distribution centre opens
Date = Wed, 16 Dec 2026 09:00:00 +0000
Message-ID = <press-kit-20261216.0900@harborlane.example>
[TRUNCATED]
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/other/working-with-saved-emails/MsgReadNativeMetadataProperties/msg-read-native-metadata-properties.txt)
{{< /tab >}}
{{< /tabs >}}

## Removing email attachments

Both root package classes representing metadata in email messages ([EmlRootPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.email/emlrootpackage) and [MsgRootPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.email/msgrootpackage)) have the common ancestor which is the [EmailRootPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.email/emailrootpackage) class. Since the MSG and EML formats have really similar functionality, in most cases, you don't need to know the exact type of a loaded message. It is possible to refer to the [EmailRootPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.email/emailrootpackage) class to access all basic features related to email messages. The following code sample shows how to remove all email message attachments using an instance of the [EmailRootPackage](https://reference.groupdocs.com/net/metadata/groupdocs.metadata.formats.email/emailrootpackage) class.


{{< tabs "email-remove-attachments" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Email;
// ...

using (Metadata metadata = new Metadata("input.eml"))
{
    var root = metadata.GetRootPackage<EmailRootPackage>();

    root.ClearAttachments();

    metadata.Save("./output.eml");
}
```
{{< /tab >}}
{{< tab "input.eml" >}}
{{< tab-text >}}
`input.eml` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/other/working-with-saved-emails/input.eml) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.eml" >}}  
```text
Binary file (EML, 6 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/other/working-with-saved-emails/EmailRemoveAttachments/output.eml)
{{< /tab >}}
{{< /tabs >}}

## Updating email fields

GroupDocs.Metadata for .NET also allows the user to update some common email fields. The code sample below demonstrates how to alter the email subject and recipients.


{{< tabs "email-update-email-fields" >}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Metadata;
using GroupDocs.Metadata.Formats.Email;
// ...

using (Metadata metadata = new Metadata("input.eml"))
{
    var root = metadata.GetRootPackage<EmailRootPackage>();
    root.EmailPackage.Recipients = new string[] { "news.desk@portellerytimes.example" };
    root.EmailPackage.CarbonCopyRecipients = new string[] { "noor.haddad@harborlane.example" };
    root.EmailPackage.Subject = "FW: Press kit: North Pier distribution centre opens";
    metadata.Save("./output.eml");
}
```
{{< /tab >}}
{{< tab "input.eml" >}}
{{< tab-text >}}
`input.eml` is the sample file used in this example. Click [here](/metadata/net/_sample_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/other/working-with-saved-emails/input.eml) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "output.eml" >}}  
```text
Binary file (EML, 287 KB)
```
[Download full output](/metadata/net/_output_files/developer-guide/advanced-usage/managing-metadata-for-specific-formats/other/working-with-saved-emails/EmailUpdateEmailFields/output.eml)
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
