---
title: Types of Mail Merge Operation in C++
second_title: Aspose.Words for C++
articleTitle: Types of Mail Merge Operation
linktitle: Types of Mail Merge Operation
type: docs
aliases:
 - /cpp/how-to-execute-mail-merge/
 - /cpp/simple-mail-merge-operation/
 - /cpp/mail-merge-with-regions/
description: "Perform two different types of Mail Merge operations: simple Mail Merge and Mail Merge with regions using C++. Simple Mail Merge repeats the entire document per each data source record, whereas Mail Merge with regions repeats only designated regions per record."
keywords: "how to execute Mail Merge c++"
weight: 20
ai_search_scope: words_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
ai_search_fast_endpoint: "https://docsearch.api.aspose.cloud/search"
url: /cpp/types-of-mail-merge-operations/
timestamp: 2024-09-24-14-35-44
---

{{% alert color="grey" %}}

## Purpose Summary

This page explains the different types of mail-merge operations supported by Aspose.Words and when to use each.

{{% /alert %}}

The main idea of Mail Merge is to automatically create a document or multiple documents based on your template and data fetched from your data source. Aspose.Words allows you to perform two different types of Mail Merge operations: simple Mail Merge and Mail Merge with regions.

The most common example of using simple Mail Merge is when you want to send a document for different clients by including their names at the beginning of the document. To do this, you need to create merge fields such as *First Name* and *Last Name* in your template, and then fill them in with data from your data source. Whereas the most common example of using Mail Merge with regions is when you want to send a document that includes specific orders with the list of all items within each order. To do this, define a region for the item list once in the template. Mail Merge repeats it for each item in the current order.

The main difference between both merge operations is that simple Mail Merge (without regions) repeats the entire document per each data source record, whereas Mail Merge with regions repeats only designated regions per record. You can think of a simple Mail Merge operation as a particular case of merge with regions where the only region is the whole document.

{{% alert color="primary" %}}

The [MailMerge](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/mailmerge/) class represents a Mail Merge functionality. With its properties, you can customize the required behavior before executing a Mail Merge operation.

{{% /alert %}}

## Simple Mail Merge Operation {#simple-mail-merge-operation}

A simple Mail Merge is used to fill the Mail Merge fields inside your template with the required data from your data source (single table representation). So it is similar to the classic Mail Merge in Microsoft Word.

You can add one or more merge fields in your template and then execute the simple Mail Merge operation. It is recommended to use it if your template does not contain any merge regions.

The main limitation of using this type is the whole document content will be repeated for each record in the data source.

### How to Execute a Simple Mail Merge Operation {#how-to-execute-a-simple-mail-merge-operation}

Once your template is ready, you can start performing the simple Mail Merge operation. Aspose.Words allows you to execute a simple Mail Merge operation using different [Execute](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/mailmerge/execute/) methods that accept various data objects as the data source.

The following code example shows how to execute a simple Mail Merge operation using the [Execute](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/mailmerge/execute/) overload for a single record:

{{< gist "aspose-words-gists" "533914df569fd0a1003bec94eff1d505" "execute-simple-mail-merge.h" >}}

You can notice the difference between the document before executing simple mail merge:

<img src="execute-simple-mail-merge-1.png" alt="simple_mail_merge_template-cpp" style="width:300px"/>

And after executing simple mail merge:

<img src="execute-simple-mail-merge-2.png" alt="execute_simple_mail_merge-cpp" style="width:300px"/>

### How to Create Multiple Merged Documents

In Aspose.Words, the standard Mail Merge operation fills only a single document with content from your data source. So, you will need to execute the Mail Merge operation multiple times to create multiple merged documents as an output.

The following code example shows how to generate multiple merged documents during a Mail Merge operation:

{{< gist "aspose-words-gists" "533914df569fd0a1003bec94eff1d505" "produce-multiple-documents.h" >}}

{{% alert color="primary" %}}

You can download the sample file of this example from [Aspose.Words GitHub](https://github.com/aspose-words/Aspose.Words-for-C/blob/master/Examples/Data/Mail%20merge%20destination%20-%20Northwind%20suppliers.docx). The example reads supplier records from [Northwind.db](https://github.com/aspose-words/Aspose.Words-for-C/blob/master/Examples/Data/Database/Northwind.db).

{{% /alert %}}

## Mail Merge with Regions

You can create different regions in your template to have special areas that you can simply fill with your data. Use the Mail Merge with regions if you want to insert tables, rows with repeating data to make your documents dynamically grow by specifying those regions within your template.

You can create nested (child) regions as well as merge regions. The main advantage of using this type is to dynamically increase parts inside a document. See [Nested Mail Merge with Regions](/words/cpp/nested-mail-merge-with-regions/) for details.

{{% alert color="primary" %}}

Information about a Mail Merge region can be obtained using the [MailMergeRegionInfo](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/mailmergeregioninfo/) class.

{{% /alert %}}

### How to Execute Mail Merge with Regions

A Mail Merge region is a specific part inside a document that has a start point and an end point. With Word merge fields, both points are represented as fields that have specific names *"TableStart:XXX"* and *"TableEnd:XXX"*. All content that is included in a Mail Merge region will automatically be repeated for every record in the data source.

Aspose.Words allows you to execute Mail Merge with regions using one of the [ExecuteWithRegions](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/mailmerge/executewithregions/) methods that accept [IMailMergeDataSource](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/imailmergedatasource/) custom data source.

The following code example shows how to use `ExecuteWithRegions` to create a table of pizza orders for each customer.

{{< gist "aspose-words-gists" "533914df569fd0a1003bec94eff1d505" "mail-merge-with-regions.h" >}}

You can notice the difference between the document before executing Mail Merge with regions:

<img src="execute-mail-merge-with-regions-1.png" alt="mail_merge_with_regions_template-cpp" style="width:850px"/>

And after executing Mail Merge with regions:

<img src="execute-mail-merge-with-regions-2.png" alt="mail_merge_with_regions_execute-cpp" style="width:850px"/>

### Limitations of Mail Merge with Regions

There are some important points that you need to consider when performing a Mail Merge with regions:

* Keep the start and end fields in the same section. A region can span ordinary paragraphs. When both fields are inside a table, place them in the same row. Place them in different cells of that row to repeat the whole row.
* Match the document's merge field names to the names in your data source, or map them with [get_MappedDataFields](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/mailmerge/get_mappeddatafields/).

If one of these rules is broken, you will get unexpected results or an exception may be thrown.

{{% alert color="primary" %}}

Without mail merge regions, the whole document content is repeated for every record in a multi-record data source.

{{% /alert %}}

------

## FAQ

1. **Q:** How do I implement a custom `IMailMergeDataSource` in C++?  
   **A:** Create a class that inherits from `Aspose::Words::MailMerging::IMailMergeDataSource` and implement the required members: `get_TableName`, `GetValue`, `MoveNext`, and `GetChildDataSource`. In `GetValue`, assign the current record’s value to the `fieldValue` output parameter and return `true` when the field exists. Return `false` for an unknown field. Use `MoveNext` to advance to the next record. Register the data source with `MailMerge::ExecuteWithRegions`.

2. **Q:** Can I use nested mail‑merge regions, and how are they defined?  
   **A:** Yes. Define inner regions with their own `TableStart:ChildRegion` and `TableEnd:ChildRegion` fields inside the outer region. When executing, the outer region's data source must provide a child data source (via `GetChildDataSource`) for each record to populate the inner region.

3. **Q:** What happens if the start and end merge fields of a region are not in the same row or cell?  
   **A:** Keep the start and end fields in the same section. A region can span ordinary paragraphs. When the markers are inside a table, keep them in the same row. Place them in different cells of that row to repeat the whole row.

4. **Q:** Do the merge field names have to match the column names in my data source?  
   **A:** By default, yes. The field name in the document is passed to `GetValue`, which looks up the corresponding value in your data source. If you need different names, map them with `MailMerge::get_MappedDataFields()->Add(documentFieldName, dataSourceFieldName)` before calling `ExecuteWithRegions`.

5. **Q:** Is it possible to use a `DataTable` directly with `ExecuteWithRegions` in C++?  
   **A:** `MailMerge::ExecuteWithRegions` accepts a custom data source. Use `IMailMergeDataSource` for a named region or `IMailMergeDataSourceRoot` to supply data sources for multiple top-level regions.
