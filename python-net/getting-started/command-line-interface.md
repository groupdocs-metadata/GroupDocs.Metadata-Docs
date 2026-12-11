---
id: command-line-interface
url: metadata/python-net/command-line-interface
title: Command Line Interface
linkTitle: Command Line Interface
second_title: Inspect, clean and export metadata from the terminal with the groupdocs-metadata CLI
weight: 6
keywords: command line, CLI, terminal, groupdocs-metadata, metadata, sanitize, remove metadata, export metadata, EXIF, shell, pipeline, CI, GroupDocs.Metadata, python
description: "Inspect, clean and export document metadata straight from the terminal with the groupdocs-metadata command-line tool — no Python script required."
productName: GroupDocs.Metadata for Python via .NET
hideChildren: False
toc: True
---

Installing the `groupdocs-metadata-net` package also puts a `groupdocs-metadata` console script on your `PATH`. It is a thin wrapper over the Python API for the cases where a Python script is overkill — shell pipelines, Make rules, CI steps, and one-off checks before a file leaves your organization.

## Prerequisites

The CLI ships inside the package, so no extra installation is needed. Make sure `groupdocs-metadata-net` 26.9 or later is installed (see [Installation]({{< ref "/metadata/python-net/getting-started/installation.md" >}})), then check the console script:

{{< tabs "cli-version" >}}
{{< tab "Command" >}}
```bash
groupdocs-metadata --version
```
{{< /tab >}}
{{< tab "Output" >}}
```text
groupdocs-metadata 26.12.0
```
{{< /tab >}}
{{< /tabs >}}

{{< alert style="info" >}}
If the `groupdocs-metadata` command is not found, the package's script directory is not on your `PATH`. The module form works everywhere and is equivalent: `python -m groupdocs.metadata`.
{{< /alert >}}

## Sample files

The examples on this page use these sample files. Download them into one folder and run the commands from there:

- [opening-photo.jpg](/metadata/python-net/_sample_files/getting-started/command-line-interface/opening-photo.jpg): a photo whose EXIF names its artist, Noor Haddad, with camera and exposure fields.
- [supplier-agreement.docx](/metadata/python-net/_sample_files/getting-started/command-line-interface/supplier-agreement.docx): a Word agreement with an author, a manager, the company, a review comment and two tracked changes.
- [press-release.pdf](/metadata/python-net/_sample_files/getting-started/command-line-interface/press-release.pdf): a PDF with a title, an author, keywords and an XMP packet.
- [budget-2027.docx](/metadata/python-net/_sample_files/getting-started/command-line-interface/budget-2027.docx): a Word document protected with the password `123`.

## Commands

Run `groupdocs-metadata --help` for the full flag listing, or `groupdocs-metadata <command> --help` for one command.

### info

Print basic information about a file.

{{< tabs "cli-info" >}}
{{< tab "Command" >}}
```bash
groupdocs-metadata info opening-photo.jpg
```
{{< /tab >}}
{{< tab "Output" >}}
```text
format:     JPEG
extension:  .jpg
mime_type:  image/jpeg
size:       63668
pages:      1
encrypted:  False
```
{{< /tab >}}
{{< /tabs >}}

Add `--json` for machine-readable output.

### show

List the metadata properties, one per line as `name = value  [tags]`. Where the engine can interpret a raw value, it is shown first with the raw value in parentheses.

{{< tabs "cli-show" >}}
{{< tab "Command" >}}
```bash
groupdocs-metadata show supplier-agreement.docx --tag person
```
{{< /tab >}}
{{< tab "Output" >}}
```text
Author = Lena Park  [person.creator, document.built_in]
LastSavedBy = Amara Osei  [person.editor, document.built_in]
Manager = Grace Holloway  [person.manager, corporate.manager, document.built_in]
dc:creator = Lena Park  [person.creator]
CommentAuthor = Amara Osei  [person.creator]
CommentAuthorInitials = AO  [person.creator]
```
{{< /tab >}}
{{< /tabs >}}

The number of properties, `# 6 properties` here, goes to standard error, so the output can be piped. Without `--tag` every property is listed. `--json` prints a list of `{"name", "type", "value", "tags"}` objects (plus `"interpreted"` where there is one).

### clean

Remove every metadata property the engine can remove.

{{< tabs "cli-clean" >}}
{{< tab "Command" >}}
```bash
groupdocs-metadata clean supplier-agreement.docx                               # writes supplier-agreement.clean.docx
groupdocs-metadata clean supplier-agreement.docx -o shared.docx                # choose the output
groupdocs-metadata clean supplier-agreement.docx -o supplier-agreement.docx    # clean in place
```
{{< /tab >}}
{{< tab "Output" >}}
```text
removed 30 properties -> supplier-agreement.clean.docx
```
{{< /tab >}}
{{< /tabs >}}

The input is never overwritten unless `-o` names it. The review comment and the tracked changes stay: they are part of the document's content, so `show` still lists their author. Built-in properties, such as a Word document's company, are left empty rather than deleted.

### remove

Remove only the properties that carry a tag.

{{< tabs "cli-remove" >}}
{{< tab "Command" >}}
```bash
groupdocs-metadata remove opening-photo.jpg --tag person.creator -o opening-photo-anon.jpg
groupdocs-metadata remove supplier-agreement.docx --tag person -o supplier-agreement-anon.docx
```
{{< /tab >}}
{{< tab "Output" >}}
```text
removed 1 properties -> opening-photo-anon.jpg
removed 3 properties -> supplier-agreement-anon.docx
```
{{< /tab >}}
{{< /tabs >}}

The photo loses its artist. The agreement loses its author, the last editor and the manager; `show supplier-agreement-anon.docx --tag person` then lists only the comment's author and initials, which `clean` leaves too.

### export

Export every property to a file. The output extension picks the format — `json`, `csv`, `xlsx`, `xls` or `xml`; pass `--format` when the name does not say. The command prints the path it wrote.

{{< tabs "cli-list-formats" >}}
{{< tab "Command" >}}
```bash
groupdocs-metadata export press-release.pdf -o metadata.json
groupdocs-metadata export opening-photo.jpg -o metadata.xlsx
```

The JSON file is a list of objects, one per property, each with a `Name` and a `Value` that holds the value's `Type` and `RawValue` (an XMP value adds its own fields, such as `Format`). A package, such as the PDF's XMP packet, is one of them as well, with the list of its properties as its value.

### list-formats

List the file formats the engine supports — extension, format family and description, one per line.

```bash
groupdocs-metadata list-formats
```
{{< /tab >}}
{{< tab "Output" >}}
```text
.3ds     THREE_DS         3DS File Format
.7z      SEVEN_ZIP        7z Archive File Format
.aar     AAR              Aar Archive File Format
.asf     ASF              Advanced Systems Format File
.avi     AVI              Audio Video Interleave File
```
{{< /tab >}}
{{< /tabs >}}

The list has 114 lines.

## Tags

`show --tag` and `remove --tag` take either a whole category or one tag in it, written `category.tag`. `show` prints each property's tags in exactly that form, so its output can be pasted back into `--tag`.

| Category | Example tags |
| :- | :- |
| `person` | `person.creator`, `person.editor`, `person.manager`, `person.publisher`, `person.artist` |
| `time` | `time.created`, `time.modified`, `time.printed`, `time.total_editing_time` |
| `content` | `content.title`, `content.subject`, `content.keywords`, `content.comment`, `content.description` |
| `corporate` | `corporate.company`, `corporate.manager` |
| `document` | `document.built_in`, `document.read_only`, `document.hidden_data`, `document.user_comment` |
| `origin` | `origin.source`, `origin.template` |
| `legal` | `legal.copyright`, `legal.owner`, `legal.usage_terms` |
| `tool` | `tool.software`, `tool.hardware` |
| `property_type` | `property_type.hash`, `property_type.location`, `property_type.digital_signature` |

An unknown tag makes the command exit with code `2` and list the tags its category has.

## Global options

| Option | Description |
| :- | :- |
| `--license SOURCE` | Apply a license file or URL before running the command. |
| `--version` | Print the CLI version and exit. |
| `--help` | Show usage help and exit. |

Every command that opens a file also takes `--password` for protected documents:

{{< tabs "cli-password" >}}
{{< tab "Command" >}}
```bash
groupdocs-metadata --license GroupDocs.Metadata.lic show budget-2027.docx --password 123 --tag person
```
{{< /tab >}}
{{< tab "Output" >}}
```text
Author = Amara Osei  [person.creator, document.built_in]
LastSavedBy = Amara Osei  [person.editor, document.built_in]
```
{{< /tab >}}
{{< /tabs >}}

Without `--password` the command exits with code `1` and suggests passing one.

{{< alert style="info" >}}
The CLI also honours the `GROUPDOCS_LIC_PATH` environment variable — when it is set, the license is applied automatically and `--license` can be omitted. See [Licensing and Evaluation]({{< ref "/metadata/python-net/getting-started/licensing-and-subscription.md" >}}).
{{< /alert >}}

Without a license the engine runs in [evaluation mode]({{< ref "/metadata/python-net/getting-started/licensing-and-subscription.md" >}}): `show` lists only part of the properties (14 of the agreement's 65), and `clean` and `remove` exit with code `1` and write nothing, because evaluation mode does not save files.

Files are read through a stream, so a read-only input works for every command that does not overwrite it.

## Exit codes

| Code | Meaning |
| :- | :- |
| `0` | Success. |
| `2` | User error — missing input file, unknown tag or export format. |
| `1` | Engine error — the error message and its .NET exception type are printed on one line to standard error. |

## When to use the Python API instead

The CLI covers inspecting, cleaning and exporting single files. Setting or adding property values, working with a format's own packages (EXIF, XMP, IPTC objects), in-memory streams and export options need the Python API — see the [Developer Guide]({{< ref "/metadata/python-net/developer-guide" >}}).

## Next Steps

- [Quick Start Guide]({{< ref "/metadata/python-net/getting-started/quick-start-guide.md" >}}): read and remove metadata with the Python API.
- [Supported File Formats]({{< ref "/metadata/python-net/getting-started/supported-document-formats.md" >}}): the formats the engine reads and writes.
- [Troubleshooting]({{< ref "/metadata/python-net/getting-started/troubleshooting" >}}): common errors and their fixes.
