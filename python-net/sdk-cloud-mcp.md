---
id: sdk-cloud-mcp
url: metadata/python-net/sdk-cloud-mcp
title: SDK, Cloud or MCP?
linkTitle: SDK, Cloud or MCP?
weight: 8
description: "Choose between GroupDocs.Metadata for Python via .NET (the on-premise SDK), GroupDocs.Metadata Cloud (a hosted REST API) and the GroupDocs.Metadata MCP server (metadata tools for AI agents)."
keywords: GroupDocs.Metadata, Python, SDK, Cloud, REST API, MCP, Model Context Protocol, AI agents, document metadata, decision guide
productName: GroupDocs.Metadata for Python via .NET
hideChildren: False
toc: True
---

GroupDocs.Metadata reaches Python code in three ways. They share the metadata engine but differ in where the documents are processed and who writes the code. This page helps you pick one.

## At a glance

| | GroupDocs.Metadata for Python via .NET (SDK) | GroupDocs.Metadata Cloud | GroupDocs.Metadata MCP server |
|---|---|---|---|
| **What it is** | A Python package (`pip install groupdocs-metadata-net`) | A hosted REST API with a Python SDK (`pip install groupdocs-metadata-cloud`) | A Model Context Protocol server with metadata tools |
| **Who calls it** | Your Python code | Your code, over HTTPS | An AI agent (Claude, Cursor, GitHub Copilot and other MCP clients) |
| **Where documents go** | Stay on your machine or server | Uploaded to GroupDocs Cloud storage | Stay on the machine that runs the server |
| **Internet access** | Not needed | Required | Not needed once installed |
| **What you can do** | The whole API: read, set, add and remove properties, found by tag or by your own condition, the EXIF, XMP, IPTC and ID3 packages, sanitizing in one call, export to JSON, CSV, Excel or XML, document info, page previews, and a `groupdocs-metadata` command | Read, add, set and remove metadata through REST endpoints | Read every property (`read_metadata`), search one document (`search_metadata`), set a property (`write_metadata`), remove metadata, all of it or by category (`remove_metadata`), read the file type, page count and encryption (`get_document_info`), check the license (`get_license_status`) |
| **Runs on** | Windows x64, Linux x64, macOS 12+ (Intel and Apple Silicon); Python 3.5 - 3.14 | Any platform that can make HTTPS calls | .NET tool (`dnx GroupDocs.Metadata.Mcp`), or its Docker image |
| **Licensing** | GroupDocs.Metadata license (evaluation mode without one) | GroupDocs Cloud subscription | GroupDocs.Metadata license |

## Choose the SDK when

- Documents must not leave your environment (compliance, privacy reviews, air-gapped systems, on-premise deployments).
- You need the whole API: every metadata package a format carries, custom properties, tag-based search, export, and previews.
- You clean metadata in batch before documents are published or ingested by a RAG pipeline, and want no network round trips.

Start with [Installation]({{< ref "metadata/python-net/getting-started/installation.md" >}}) and [Hello, World!]({{< ref "metadata/python-net/getting-started/hello-world.md" >}}). To inspect or clean files without writing code, use the [`groupdocs-metadata` command]({{< ref "metadata/python-net/getting-started/command-line-interface.md" >}}) that comes with the package.

## Choose GroupDocs.Metadata Cloud when

- You prefer a managed service to installing and updating a package.
- Your application already works with cloud storage, or runs where installing native packages is not possible.

See the [GroupDocs.Metadata Cloud SDK for Python](https://pypi.org/project/groupdocs-metadata-cloud/) and its [documentation](https://docs.groupdocs.cloud/metadata/).

## Choose the MCP server when

- An AI agent should read or clean a document's metadata itself, as a step in a conversation or a workflow: who wrote this file, does this photo carry GPS coordinates, strip everything before it is sent.
- You want local processing for an agent: the server runs next to your project, and documents stay on that machine.

See the [GroupDocs.Metadata MCP server]({{< ref "metadata/mcp/_index.md" >}}) documentation.

## Combine them

- **SDK + documentation MCP server**: when an AI coding assistant writes Python code against this package, connect it to the [documentation MCP server](https://docs.groupdocs.com/mcp) and let it read the `AGENTS.md` shipped inside the package. See [AI Agents & LLM Integration]({{< ref "metadata/python-net/agents-and-llm-integration.md" >}}).
- **SDK in production, MCP server for exploring**: let an agent show you what your documents carry through the MCP server, then write the cleanup rules you settle on with the SDK.
