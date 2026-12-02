---
title: Clean Up Before or During Mail Merge
second_title: Aspose.Words for C++
articleTitle: Clean Up Before or During a Mail Merge Operation
linktitle: Clean Up Before or During a Mail Merge Operation
type: docs
description: "Apply different cleaning and removing options such as deleting merge fields before performing a Mail Merge operation or removing unused regions during a Mail Merge operation."
keywords: "cleanup options Mail Merge c#"
weight: 10
ai_search_scope: words_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
ai_search_fast_endpoint: "https://docsearch.api.aspose.cloud/search"
url: /cpp/clean-up-before-or-during-mail-merge/
timestamp: 2024-01-27-14-07-04
---

{{% alert color="grey" %}}

## Purpose Summary

This page explains how to perform cleanup operations before or during a mail merge to ensure document integrity.

{{% /alert %}}

Aspose.Words allows you to apply different cleaning and removing options such as deleting merge fields before performing a Mail Merge operation or removing unused regions during a Mail Merge operation. This section will explain how to delete merged fields and how to set up a removing option.

## Delete Merged Fields

When you are using some long template that is created by someone else, you may want to delete all the merge fields that already exist in that template before performing a Mail Merge operation. You can use the [DeleteFields](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/mailmerge/deletefields/) method if you want to delete all merge fields from a document without executing a Mail Merge operation. This method is not affected by any removing options of the [get_CleanupOptions()](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/mailmerge/get_cleanupoptions/) property and executing it only removes merged fields, not any containing fields or empty paragraphs.

The following code example shows how to delete all merge fields from your template without executing a Mail Merge operation:

{{< gist "aspose-words-gists" "d8493068a7e1bf6b4b8a3aa992e4c561" "delete-fields.h" >}}

## Set Up a `Removing` Option

Aspose.Words enables you to remove unmerged fields, regions, and paragraphs from a template during a Mail Merge operation using removing options.

Use the **CleanupOptions** property along with the [MailMergeCleanupOptions](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/mailmergecleanupoptions/) enumeration to set the removing option. Specify which items you want to remove by choosing the following options (you can combine more than one):

* Remove empty paragraphs
* Remove unused regions
* Remove unused fields
* Remove containing fields
* Remove static fields
* Remove empty table rows

You can consider a merge field as unmerged in one of the following conditions:

1. If the merge field in the data source does not have a column or a mapping field.
2. If the merge field in the data source contains a mapping field but the data is null.

{{% alert color="primary" %}}

When merging data from separate sources, set options that remove unused fields or regions just before the last merge that needs them.

{{% /alert %}}

### Remove Empty Paragraphs

A paragraph that only includes merge fields will be empty when the Mail Merge process removes all its merge fields as unmerged. Those empty paragraphs can add unwanted space and change how the generated report will look. You may face two situations with paragraphs during a Mail Merge operation:

1. The Mail Merge field will be merged with empty data.
2. The merge field is unused and will be removed.

In both situations the **RemoveEmptyParagraphs** option will automatically remove empty paragraphs from the document. Also, it will remove the `TableStart` and TableEnd merge fields if the rest of the paragraph is empty.

The following code example shows how to remove the empty paragraphs:

{{< gist "aspose-words-gists" "d8493068a7e1bf6b4b8a3aa992e4c561" "remove-empty-paragraphs.h" >}}

{{% alert color="primary" %}}

You can download the sample file of this example from [Aspose.Words GitHub](https://github.com/aspose-words/Aspose.Words-for-C/blob/master/Examples/Data/Table%20with%20fields.docx).

{{% /alert %}}

### Remove Unused Regions

In previous versions of Aspose.Words, empty Mail Merge regions were removed from the document automatically during the Mail Merge operation. With the latest version of Aspose.words, empty Mail Merge regions remain after the Mail Merge operation by default. However, you can use the **RemoveUnusedRegions** option to remove the unused Mail Merge regions during the Mail Merge operation. For example, you can merge a document with an empty data source containing no data tables that lead to unused regions in the document.

The following code example shows how to remove the unused merge regions:

{{< gist "aspose-words-gists" "d8493068a7e1bf6b4b8a3aa992e4c561" "remove-unmerged-regions.h" >}}

{{% alert color="primary" %}}

You can download the sample file of this example from [Aspose.Words GitHub](https://github.com/aspose-words/Aspose.Words-for-C/blob/master/Examples/Data/Mail%20merge%20destination%20-%20Northwind%20suppliers.docx).

{{% /alert %}}

**Note**: This option will remove any Mail Merge region in the document which is not found in the current data source. If you are merging data from many data sources by using separate calls of [ExecuteWithRegions](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/mailmerge/executewithregions/) then you need to make sure that this option is enabled only with the very last merge operation. Otherwise, all unused Mail Merge regions will be removed from the document before they can be merged.

### Remove Unused Fields

Aspose.Words allows you to remove any unused Mail Merge fields by assigning the **RemoveUnusedFields** flag to **CleanupOptions**. This option will remove merge fields that don't have the corresponding data in the data source.

The following code example shows how to remove any unused merge fields from a document automatically during a Mail Merge operation:

{{< gist "aspose-words-gists" "d8493068a7e1bf6b4b8a3aa992e4c561" "remove-unused-fields.h" >}}

### Removing Containing Fields

A merge field can be contained within another field such as an **IF** field or a formula field. Remove this outer field when the merge field is merged or removed from the document.

The following code example shows how to remove fields that contain merge fields from a document:

{{< gist "aspose-words-gists" "d8493068a7e1bf6b4b8a3aa992e4c561" "remove-containing-fields.h" >}}

**Note**: This option will only remove a containing field if the field was actually merged with data or if the merge field was removed by using the **RemoveUnusedFields** option. This option matches the behavior of Microsoft Word during Mail Merge which always automatically removes outer fields from a merged field and keeps only the plain text result.

### Remove Empty Table Rows

Aspose.Words allows you to remove empty table rows by assigning the **RemoveEmptyTableRows** flag to **CleanupOptions**. This option removes empty rows that contain Mail Merge regions.

The following code example shows how to remove empty table rows that contain Mail Merge regions from a document:

{{< gist "aspose-words-gists" "d8493068a7e1bf6b4b8a3aa992e4c561" "remove-empty-table-rows.h" >}}

------ 

## Troubleshoot

1. **Problem:** After a mail merge an empty paragraph remains above a merge field, creating unwanted space.  
   **Solution:** Enable the `RemoveEmptyParagraphs` flag in `CleanupOptions` before executing the merge. This removes paragraphs that become empty after fields are cleared. If a separate blank paragraph remains, inspect the template and remove that paragraph if it is unnecessary.

2. **Problem:** Unused mail‑merge regions are still present in the generated document even though `RemoveUnusedRegions` was set.  
   **Solution:** Ensure that `MailMergeCleanupOptions::RemoveUnusedRegions` is applied on the **last** call to `MailMerge::ExecuteWithRegions`. When merging data from multiple sources, set the flag only on the final merge; earlier calls will otherwise delete regions prematurely.

3. **Problem:** Cleanup options (e.g., `RemoveUnusedFields`, `RemoveEmptyTableRows`) have no effect when performing several `ExecuteWithRegions` calls.  
   **Solution:** Set the desired cleanup flags before the `ExecuteWithRegions` call that should apply them.

------ 

## FAQ

1. **Q:** How can I delete all merge fields from a template before performing a mail merge?  
   **A:** Use the `DeleteFields` method of the `MailMerge` object. It removes every merge field without executing a mail merge, leaving the rest of the document untouched.  

   ```cpp
   System::SharedPtr<Aspose::Words::Document> doc = MakeObject<Aspose::Words::Document>(u"Template.docx");
   doc->get_MailMerge()->DeleteFields();
   doc->Save(u"CleanTemplate.docx");
   ```

2. **Q:** Which `CleanupOptions` remove empty paragraphs that become blank after a mail merge?  
   **A:** Set the `RemoveEmptyParagraphs` flag from the `MailMergeCleanupOptions` enumeration using `set_CleanupOptions` before the merge.

   ```cpp
   System::SharedPtr<Aspose::Words::Document> doc = MakeObject<Aspose::Words::Document>(u"Template.docx");
   doc->get_MailMerge()->set_CleanupOptions(
       Aspose::Words::MailMerging::MailMergeCleanupOptions::RemoveEmptyParagraphs);
   doc->get_MailMerge()->Execute(System::MakeArray<System::String>({u"FullName"}),
       System::MakeArray<System::SharedPtr<System::Object>>({System::ObjectExt::Box<System::String>(u"James Bond")}));
   ```

3. **Q:** How do I automatically remove merge fields that have no matching column in the data source?  
   **A:** Enable the `RemoveUnusedFields` option. During execution, any field without a corresponding column (or with a null value) is removed from the document.  

   ```cpp
   System::SharedPtr<Aspose::Words::Document> doc = MakeObject<Aspose::Words::Document>(u"Template.docx");
   doc->get_MailMerge()->set_CleanupOptions(
       Aspose::Words::MailMerging::MailMergeCleanupOptions::RemoveUnusedFields);
   doc->get_MailMerge()->Execute(System::MakeArray<System::String>({u"FullName"}),
       System::MakeArray<System::SharedPtr<System::Object>>({System::ObjectExt::Box<System::String>(u"James Bond")}));
   ```

4. **Q:** What is the best way to delete outer fields (e.g., IF, formula) that contain a merge field after the merge?  
   **A:** Use the `RemoveContainingFields` flag. It removes the outer field only when the inner merge field has been merged or removed, mimicking Word's native behavior.  

   ```cpp
   System::SharedPtr<Aspose::Words::Document> doc = MakeObject<Aspose::Words::Document>(u"Template.docx");
   doc->get_MailMerge()->set_CleanupOptions(
       Aspose::Words::MailMerging::MailMergeCleanupOptions::RemoveContainingFields);
   doc->get_MailMerge()->Execute(System::MakeArray<System::String>({u"FullName"}),
       System::MakeArray<System::SharedPtr<System::Object>>({System::ObjectExt::Box<System::String>(u"James Bond")}));
   ```

5. **Q:** How can I get rid of empty table rows that only contain merge fields?  
   **A:** Place the merge region in the table row and enable `MailMergeCleanupOptions::RemoveEmptyTableRows` before calling `ExecuteWithRegions`. See [Remove Empty Table Rows](#remove-empty-table-rows) for the example.