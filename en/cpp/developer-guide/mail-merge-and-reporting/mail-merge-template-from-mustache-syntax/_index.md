---
title: Mail Merge Template from Mustache Syntax in C++
second_title: Aspose.Words for C++
articleTitle: Mail Merge Template from Mustache Syntax
linktitle: Mail Merge Template from Mustache Syntax
type: docs
description: "Create Mail Merge templates with Mustache syntax in C++. Fill simple placeholders, repeat sections, and combine tags with Word IF fields."
keywords: "mail merge template mustache syntax c++"
weight: 40
ai_search_scope: words_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
ai_search_fast_endpoint: "https://docsearch.api.aspose.cloud/search"
url: /cpp/mail-merge-template-from-mustache-syntax/
timestamp: 2026-11-26-00-00-00
---

{{% alert color="grey" %}}

## Purpose Summary

This page explains how to create mail-merge templates using Mustache syntax and how Aspose.Words interprets template tags.

{{% /alert %}}

Aspose.Words allows you to create templates with Mustache syntax in addition to the familiar templates. A Mustache tag consists of a field name enclosed in double curly braces, such as `{{FirstName}}`. Mail Merge replaces the tag with the corresponding value from the data source.

Use text placeholders in templates such as TXT or HTML. In Word templates, you can use Word merge fields, Mustache tags, or both. The Aspose.Words `foreach` tag marks a repeating section, which serves the same purpose as a Mail Merge region.

## Create a Mustache Template

Let's suppose that you need to send the same email to several recipients and personalize the greeting with each recipient's first name. You could replace the recipient's first name with a placeholder:

> Dear {{FirstName}},

You can type the tag directly in a template or insert it programmatically with [DocumentBuilder](https://reference.aspose.com/words/cpp/aspose.words/documentbuilder/). To have Mail Merge process the tag, call [set_UseNonMergeFields](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/mailmerge/set_usenonmergefields/) with `true`.

The following example calls [Execute](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/mailmerge/execute/) with one record to produce the greeting “Dear Ada,”:

{{< gist "aspose-words-gists" "c1bbd76f39074502f828f4ae24ee3681" "mustache-greeting.h" >}}

To create a separate document for each recipient, run the merge against a fresh copy of the template for each record. See [How to Create Multiple Merged Documents](/words/cpp/types-of-mail-merge-operations/#how-to-create-multiple-merged-documents).

## Work with Mustache Syntax

Use `{{#foreach list}}` to begin a repeating section and `{{/foreach list}}` to end it. The name `list` must match the region name returned by [get_TableName](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/imailmergedatasource/get_tablename/). Mail Merge repeats the content inside the section for each record in the custom data source.

The following C++ example uses [IMailMergeDataSource](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/imailmergedatasource/) to provide values for the `Number` tag. [ExecuteWithRegions](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/mailmerge/executewithregions/) produces two lines, “Number 1” and “Number 2”.

{{< gist "aspose-words-gists" "c1bbd76f39074502f828f4ae24ee3681" "mustache-syntax-using-data-table.h" >}}

## Use `IF` Fields to Make a Mail Merge Intelligent

Aspose.Words allows you to use Mail Merge fields and Mustache tags with a Word `IF` field. For example, use an `IF` field to suppress spaces or punctuation when a field is blank. The condition can refer to a merge field or a Mustache tag.

The following example loads a [Word template](https://github.com/aspose-words/Aspose.Words-for-C/blob/37ec0d81af266736c566bd082e99321c5da80e56/Examples/Data/Mail%20merge%20destinations%20-%20Mustache%20syntax.docx) that already contains an `IF` field with a Mustache tag. Place `Mail merge destinations - Mustache syntax.docx` in `MyDir`, the examples' data directory. Mail Merge replaces `{{GENDER}}` with `MALE` and the `IF` field displays “true text”.

{{< gist "aspose-words-gists" "c1bbd76f39074502f828f4ae24ee3681" "use-if-else-mustache.h" >}}

## Related APIs

- [Document](https://reference.aspose.com/words/cpp/aspose.words/document/)
- [MailMerge](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/mailmerge/)
- [set_UseNonMergeFields](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/mailmerge/set_usenonmergefields/)
- [ExecuteWithRegions](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/mailmerge/executewithregions/)
- [IMailMergeDataSource](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/imailmergedatasource/)

## FAQ

1. **Q:** How do I enable Mustache tags during a mail-merge operation?\
   **A:** Call `set_UseNonMergeFields(true)` on the document's `MailMerge` object before calling `Execute` or `ExecuteWithRegions`.

2. **Q:** How do I repeat a section for each record?\
   **A:** Wrap the section in `{{#foreach list}}` and `{{/foreach list}}`. Pass a data source whose `get_TableName()` returns `list` to `ExecuteWithRegions`.

3. **Q:** Can I combine Mustache tags with Word `IF` fields?\
   **A:** Yes. Insert a Word `IF` field with a tag in its condition, then enable `set_UseNonMergeFields(true)` before the merge.

4. **Q:** How do I create a Mustache template programmatically?\
   **A:** Use `DocumentBuilder::Write` to insert tags such as `{{FirstName}}` as plain text, then save the document in a supported format.
