---
id: supported-document-formats
url: metadata/python-net/supported-document-formats
title: Supported Document Formats
linkTitle: Supported Document Formats
weight: 4
keywords: file formats, supported formats, metadata, GroupDocs.Metadata, EXIF, XMP, IPTC, Microsoft Office, PDF, images, audio, video, archives, CAD, email
description: "Complete list of the 110+ file formats GroupDocs.Metadata for Python via .NET reads metadata from, and which of them it can edit and remove metadata in: Microsoft Office, PDF, images, audio, video, archives, CAD, email, fonts, and more."
productName: GroupDocs.Metadata for Python via .NET
hideChildren: False
toc: True
---

{{< alert style="tip" >}}

Need to check or clean the metadata of a file online? Try the [GroupDocs.Metadata App](https://products.groupdocs.app/metadata/total) to view and remove the metadata of DOCX, PDF, JPEG, and more.

{{< /alert >}}

This topic lists the file formats supported by GroupDocs.Metadata for Python via .NET. For each format the table shows whether the format is detected automatically, and whether its metadata can be read, edited and removed. You can use the input below to filter supported formats by extension.

To get the same list at run time, call `FileType.get_supported_file_types()` or run `groupdocs-metadata list-formats`.

{{< table-filter placeholder="Start typing to find file format" >}}

## Archive and compression file formats

| Format | Description | Automatic format detection | Read | Edit | Remove |
| --- | --- | :---: | :---: | :---: | :---: |
| [7Z](https://docs.fileformat.com/compression/7z/) | 7-Zip Compressed File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| AAR | Android Archive | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |   |   |
| [BZ2](https://docs.fileformat.com/compression/bz2) | Bzip2 Compressed File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |   |   |
| [CB7](https://docs.fileformat.com/compression/cb7/) | Comic Book 7-Zip Archive | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [CBR](https://docs.fileformat.com/ebook/cbr/) | Comic Book RAR Archive | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |   |   |
| CBT | Comic Book TAR Archive | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |   |   |
| [CBZ](https://docs.fileformat.com/ebook/cbz/) | Comic Book ZIP Archive | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [GZ](https://docs.fileformat.com/compression/gz) | Gnu Zipped Archive | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |   |   |
| [JAR](https://docs.fileformat.com/programming/jar/) | Java Archive | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [RAR](https://docs.fileformat.com/compression/rar) | WinRAR Compressed Archive | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |   |   |
| [TAR](https://docs.fileformat.com/compression/tar) | Consolidated Unix File Archive | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |   |   |
| [XZ](https://docs.fileformat.com/compression/xz/) | XZ Compressed Archive | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |   |   |
| [ZIP](https://docs.fileformat.com/compression/zip) | Zipped File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [ZIPX](https://docs.fileformat.com/compression/zipx/) | Extended Zip File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [ZST](https://docs.fileformat.com/compression/zst/) | Zstandard Archive | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |   |   |

## Audio file formats

| Format | Description | Automatic format detection | Read | Edit | Remove |
| --- | --- | :---: | :---: | :---: | :---: |
| [MP3](https://docs.fileformat.com/audio/mp3/) | MP3 Audio File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [OGG](https://docs.fileformat.com/audio/ogg/) | A ogg file | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [WAV](https://docs.fileformat.com/audio/wav/) | WAV Audio File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |

## CAD and 3D file formats

| Format | Description | Automatic format detection | Read | Edit | Remove |
| --- | --- | :---: | :---: | :---: | :---: |
| [3DS](https://docs.fileformat.com/3d/3ds/) | 3DS File Format | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |   |   |
| [DAE](https://docs.fileformat.com/3d/dae/) | Dae File Format | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [DWG](https://docs.fileformat.com/cad/dwg/) | AutoCAD Drawing | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [DXF](https://docs.fileformat.com/cad/dxf/) | Drawing Exchange Format | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [FBX](https://docs.fileformat.com/3d/fbx/) | Fbx File Format | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [GLTF](https://docs.fileformat.com/3d/gltf/) | gLFT File Format | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [STL](https://docs.fileformat.com/cad/stl/) | Stereolithography File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |   |   |

## eBook file formats

| Format | Description | Automatic format detection | Read | Edit | Remove |
| --- | --- | :---: | :---: | :---: | :---: |
| [EPUB](https://docs.fileformat.com/ebook/epub/) | Open EBook Format | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [FB2](https://docs.fileformat.com/ebook/fb2/) | FictionBook 2.0 File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [MOBI](https://docs.fileformat.com/ebook/mobi/) | Mobipocket EBook | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |

## Email file formats

| Format | Description | Automatic format detection | Read | Edit | Remove |
| --- | --- | :---: | :---: | :---: | :---: |
| [EML](https://docs.fileformat.com/email/eml/) | Email Message | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [MSG](https://docs.fileformat.com/email/msg/) | Outlook Message Item File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |

## Font file formats

| Format | Description | Automatic format detection | Read | Edit | Remove |
| --- | --- | :---: | :---: | :---: | :---: |
| OTC | OpenType Font Collection File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [OTF](https://docs.fileformat.com/font/otf/) | OpenType Font File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [TTC](https://docs.fileformat.com/font/ttc/) | TrueType Font Collection File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [TTF](https://docs.fileformat.com/font/ttf/) | TrueType Font File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |

## GIS file formats

| Format | Description | Automatic format detection | Read | Edit | Remove |
| --- | --- | :---: | :---: | :---: | :---: |
| [GEOJSON](https://docs.fileformat.com/gis/geojson/) | GeoJson File Format | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |   |   |
| [GML](https://docs.fileformat.com/gis/gml/) | Gml File Format | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |   |   |
| [GPX](https://docs.fileformat.com/gis/gpx/) | Gpx File Format | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |   |   |
| [KML](https://docs.fileformat.com/gis/kml/) | Kml File Format | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |   |   |
| [OSM](https://docs.fileformat.com/gis/osm/) | Osm File Format | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |   |   |
| [SHP](https://docs.fileformat.com/gis/shp/) | Shp File Format | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |   |   |
| TOPOJSON | TopoJson File Format | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |   |   |

## Image file formats

| Format | Description | Automatic format detection | Read | Edit | Remove |
| --- | --- | :---: | :---: | :---: | :---: |
| [AVIF](https://docs.fileformat.com/image/avif/) | A avif file | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [BMP](https://docs.fileformat.com/image/bmp/) | Bitmap Image | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [CR2](https://docs.fileformat.com/image/cr2/) | Digital photography RAW format created by Canon | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [DICOM](https://docs.fileformat.com/image/dcm/) | DICOM Image | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [DJV](https://docs.fileformat.com/image/djvu/) | DjVu Image | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [DJVU](https://docs.fileformat.com/image/djvu/) | DjVu Image | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [DNG](https://docs.fileformat.com/image/dng/) | Digital Negative Image | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [EMF](https://docs.fileformat.com/image/emf/) | Enhanced Windows Metafile | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [GIF](https://docs.fileformat.com/image/gif/) | Graphical Interchange Format | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [HEIC](https://docs.fileformat.com/image/heic/) | High-Efficiency Container Image | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [HEIF](https://docs.fileformat.com/image/heif/) | High-Efficiency Container Image | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [J2K](https://docs.fileformat.com/image/j2k/) | JPEG 2000 Image | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [JP2](https://docs.fileformat.com/image/jp2/) | JPEG 2000 Core Image File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [JPE](https://docs.fileformat.com/image/jpeg/) | JPEG Image | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [JPEG](https://docs.fileformat.com/image/jpeg) | JPEG Image | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [JPF](https://docs.fileformat.com/image/jpf/) | JPEG 2000 Image | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [JPG](https://docs.fileformat.com/image/jpeg) | JPEG Image | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [JPM](https://docs.fileformat.com/image/jpm/) | JPEG 2000 Multi-layer Image Format | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [JPX](https://docs.fileformat.com/image/jpx/) | JPEG 2000 Image File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| MJ2 | JPEG 2000 Core Image File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [PNG](https://docs.fileformat.com/image/png/) | Portable Network Graphics | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [PSD](https://docs.fileformat.com/image/psd/) | Adobe Photoshop Document | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [SVG](https://docs.fileformat.com/page-description-language/svg/) | Scalable Vector Graphics File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [TIF](https://docs.fileformat.com/image/tiff/) | Tagged Image File Format | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [TIFF](https://docs.fileformat.com/image/tiff/) | Tagged Image File Format | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [WEBP](https://docs.fileformat.com/image/webp/) | WebP Image | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [WMF](https://docs.fileformat.com/image/wmf/) | Windows Metafile | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |

## Note-taking file formats

| Format | Description | Automatic format detection | Read | Edit | Remove |
| --- | --- | :---: | :---: | :---: | :---: |
| [ONE](https://docs.fileformat.com/note-taking/one/) | Microsoft OneNote Document | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |

## PDF file formats

| Format | Description | Automatic format detection | Read | Edit | Remove |
| --- | --- | :---: | :---: | :---: | :---: |
| [PDF](https://docs.fileformat.com/pdf/) | Adobe Portable Document Format | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |

## Presentation file formats

| Format | Description | Automatic format detection | Read | Edit | Remove |
| --- | --- | :---: | :---: | :---: | :---: |
| [POT](https://docs.fileformat.com/presentation/pot/) | Microsoft PowerPoint 97-2003 Template | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [POTM](https://docs.fileformat.com/presentation/potm/) | Microsoft PowerPoint Macro-Enabled Template | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [POTX](https://docs.fileformat.com/presentation/potx/) | Microsoft PowerPoint Template | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [PPS](https://docs.fileformat.com/presentation/pps/) | Microsoft PowerPoint 97-2003 Slide Show | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [PPSM](https://docs.fileformat.com/presentation/ppsm/) | Microsoft PowerPoint Macro-Enabled Slide Show | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [PPSX](https://docs.fileformat.com/presentation/ppsx/) | Microsoft PowerPoint Slide Show | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [PPT](https://docs.fileformat.com/presentation/ppt/) | Microsoft PowerPoint 97-2003 Presentation | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [PPTM](https://docs.fileformat.com/presentation/pptm/) | Microsoft PowerPoint Macro-Enabled Presentation | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [PPTX](https://docs.fileformat.com/presentation/pptx/) | Microsoft PowerPoint Presentation | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |

## Project management file formats

| Format | Description | Automatic format detection | Read | Edit | Remove |
| --- | --- | :---: | :---: | :---: | :---: |
| [MPP](https://docs.fileformat.com/project-management/mpp/) | Microsoft Project | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [MPT](https://docs.fileformat.com/project-management/mpt/) | Microsoft Project Template | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |

## Spreadsheet file formats

| Format | Description | Automatic format detection | Read | Edit | Remove |
| --- | --- | :---: | :---: | :---: | :---: |
| [ODS](https://docs.fileformat.com/spreadsheet/ods/) | OpenDocument Spreadsheet | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [XLS](https://docs.fileformat.com/spreadsheet/xls/) | Microsoft Excel 97-2003 Workbook | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [XLSB](https://docs.fileformat.com/spreadsheet/xlsb/) | Microsoft Excel Binary Workbook | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [XLSM](https://docs.fileformat.com/spreadsheet/xlsm/) | Microsoft Excel Macro-Enabled Workbook | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [XLSX](https://docs.fileformat.com/spreadsheet/xlsx/) | Microsoft Excel Workbook | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [XLT](https://docs.fileformat.com/spreadsheet/xlt/) | Microsoft Excel 97-2003 Template | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [XLTM](https://docs.fileformat.com/spreadsheet/xltm/) | Microsoft Excel Macro-Enabled Template | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [XLTX](https://docs.fileformat.com/spreadsheet/xltx/) | Microsoft Excel Template | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |

## Video file formats

| Format | Description | Automatic format detection | Read | Edit | Remove |
| --- | --- | :---: | :---: | :---: | :---: |
| [ASF](https://docs.fileformat.com/video/wmv/) | Advanced Systems Format File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [AVI](https://docs.fileformat.com/video/avi/) | Audio Video Interleave File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [FLV](https://docs.fileformat.com/video/flv/) | Animate Video File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [MK3D](https://docs.fileformat.com/video/mk3d/) | Matroska 3D Video File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [MKA](https://docs.fileformat.com/audio/mka/) | Matroska Audio File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [MKV](https://docs.fileformat.com/video/mkv/) | Matroska Video File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [MOV](https://docs.fileformat.com/video/mov/) | Apple QuickTime Movie | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [QT](https://docs.fileformat.com/video/qt/) | Apple QuickTime Movie | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [WEBM](https://docs.fileformat.com/video/webm/) | Matroska Video File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |

## Visio file formats

| Format | Description | Automatic format detection | Read | Edit | Remove |
| --- | --- | :---: | :---: | :---: | :---: |
| [VDX](https://docs.fileformat.com/image/vdx/) | Visio Drawing XML File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [VSD](https://docs.fileformat.com/image/vsd/) | Visio 2003-2010 Drawing | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [VSDX](https://docs.fileformat.com/image/vsdx/) | Visio Drawing | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [VSS](https://docs.fileformat.com/image/vss/) | Visio 2003-2010 Stencil | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [VSX](https://docs.fileformat.com/image/vsx/) | Visio Stencil XML File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [VTX](https://docs.fileformat.com/image/vtx/) | Visio Template XML File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |

## Word processing file formats

| Format | Description | Automatic format detection | Read | Edit | Remove |
| --- | --- | :---: | :---: | :---: | :---: |
| [DOC](https://docs.fileformat.com/word-processing/doc/) | Microsoft Word 97-2003 Document | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [DOCM](https://docs.fileformat.com/word-processing/docm/) | Microsoft Word Macro-Enabled Document | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [DOCX](https://docs.fileformat.com/word-processing/docx/) | Microsoft Word Document | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [DOT](https://docs.fileformat.com/word-processing/dot/) | Microsoft Word 97-2003 Template | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [DOTM](https://docs.fileformat.com/word-processing/dotm/) | Microsoft Word Macro-Enabled Template | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [DOTX](https://docs.fileformat.com/word-processing/dotx/) | Microsoft Word Template | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [ODT](https://docs.fileformat.com/word-processing/odt/) | OpenDocument Text | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |

## Other file formats

| Format | Description | Automatic format detection | Read | Edit | Remove |
| --- | --- | :---: | :---: | :---: | :---: |
| [TORRENT](https://docs.fileformat.com/misc/torrent/) | BitTorrent File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| [VCF](https://docs.fileformat.com/email/vcf/) | vCard (Virtual Contact) File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |
| VCR | vCard File | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) | ![(tick)](/metadata/python-net/images/check-blue.png) |

The [Developer Guide](/metadata/python-net/developer-guide/) shows how to read, edit and remove metadata; the same code works for every format above.
