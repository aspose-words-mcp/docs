---
title: Mail Merge Template
second_title: Aspose.Words for C++
articleTitle: Mail Merge Template
linktitle: Mail Merge Template
type: docs
description: "Create a Mail Merge template to define fixed content in output documents, and then generate merge documents using the merge fields."
keywords: "create Mail Merge template c++"
weight: 10
ai_search_scope: words_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
ai_search_fast_endpoint: "https://docsearch.api.aspose.cloud/search"
url: /cpp/mail-merge-template/
timestamp: 2024-01-31-14-23-37
---

{{% alert color="grey" %}}

## Purpose Summary

This page explains how to build and use mail-merge templates for document generation.

{{% /alert %}}

It is common to use a merge template as the base document for a Mail Merge operation either if it is a simple Mail Merge or Mail Merge with regions. Mail merge with regions is more powerful and popular than the simple mail merge. Simple Mail Merge is considered as a particular case of Mail Merge with regions where the region is the entire document. All is explained in the next article “Types of Mail Merge Operation” in more detail.

The template ensures that the text in the output merged document is formatted correctly, and the Mail Merge operation guarantees that the text from the data source is correctly entered into the merge template.

Aspose.Words provides the ability to create a Mail Merge template to define fixed content and then generate merge documents using the merge fields. Thus, the merge template will have the necessary text, which is the same in all of the output documents, and the merge fields to fill in the changing content. As a result, information from the specified data source will be added to the merge template through these fields during the generation of the merged document.

## What is a Mail Merge Template

A Mail Merge template is a personalized document that contains the fixed data and the merged fields where you want the variable text to be. A merge template can be in any format that supports fields, for example, DOC, DOCX, DOT, DOTX, RTF. In addition, you can use a [Mail Merge template from Mustache syntax](/words/cpp/mail-merge-template-from-mustache-syntax/).

You can create a merge template to be a model for new documents, and it should include the main text that needs to be the same for each version of the merged document. Adding merge fields inside the template will represent the personalization data such as names or addresses that are fetched from a data source. A Mail Merge operation will automatically insert the personalization data from your data source to your merge template document.

In addition, you can add a Mail Merge region in your template by inserting two Mail Merge fields to mark the beginning and the end of the mail region. The next article “Types of Mail Merge Operation” explains that in more detail.

## Create a Mail Merge Template

You can create a template and add specific merge fields to it, that will be replaced by the values from the data source either manually, for example, using Microsoft Word, or programmatically using Aspose.Words. In this article, we will look at the programmatic way of creating a template.

Use the [DocumentBuilder](https://reference.aspose.com/words/cpp/aspose.words/documentbuilder/) class to create the required merge template using Aspose.Words. You can include a text, a merge field, and a line break in such a template using the [InsertTextInput](https://reference.aspose.com/words/cpp/aspose.words/documentbuilder/inserttextinput/), [InsertField](https://reference.aspose.com/words/cpp/aspose.words/documentbuilder/insertfield/), and [InsertParagraph](https://reference.aspose.com/words/cpp/aspose.words/documentbuilder/insertparagraph/) methods.

The following code example shows how to create a Mail Merge template:

{{< gist "aspose-words-gists" "ddccf77b5913aa75ccc9ddbc0b9b0937" "create-mail-merge-template.h" >}}

The picture below shows the created template:

<img src="mail-merge-template-1.png" alt="mail_merge_template-cpp" style="width:650px"/>

## Customize a Mail Merge Template Properties

Aspose.Words allows you to customize your template through many properties. Template customization will be described below through an example of customizing some properties of images and text.

### Customize Image Properties

You can specify the image properties using the [ImageFieldMergingArgs](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/imagefieldmergingargs/) class. Note that you can insert an image from a database as described in [Insert Images from a Database](/words/cpp/insert-checkboxes-text-input-or-images-mail-merge/#insert-images-from-a-database).

The following code example shows how to specify the image file name and image size:

{{< gist "aspose-words-gists" "ddccf77b5913aa75ccc9ddbc0b9b0937" "image-field-merging.h" >}}

### Customize Text Properties

You can use the [get_Text()](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/fieldmergingargs/get_text/) property to insert text into the document for the current merge field. Also, you can change the formatting of texts and paragraphs inside your template using [Font](https://reference.aspose.com/words/cpp/aspose.words/font/) and [ParagraphFormat](https://reference.aspose.com/words/cpp/aspose.words/paragraphformat/) classes. You can handle the text to be inserted before or after the merge field by using the [get_TextBefore()](https://reference.aspose.com/words/cpp/aspose.words.fields/fieldmergefield/get_textbefore/) and [get_TextAfter()](https://reference.aspose.com/words/cpp/aspose.words.fields/fieldmergefield/get_textafter/) properties that are included in the [FieldMergeField](https://reference.aspose.com/words/cpp/aspose.words.fields/fieldmergefield/) class.

The following code example shows how to insert Check Boxes or HTML during Mail Merge operation:

{{< gist "aspose-words-gists" "ddccf77b5913aa75ccc9ddbc0b9b0937" "mail-merge-form-fields.h" >}}

{{% alert color="primary" %}}

You can download the sample file of this example from [Aspose.Words GitHub](https://github.com/aspose-words/Aspose.Words-for-C/blob/master/Examples/Data/Mail%20merge%20destinations%20-%20Fax.docx).

You can also check the implementation of the `HandleMergeField` class in [Insert Checkboxes and Text Input during Mail Merge](/words/cpp/insert-checkboxes-text-input-or-images-mail-merge/#insert-checkboxes-and-text-input-during-mail-merge).

{{% /alert %}}

## See Also

* For more details about how to create templates in Microsoft Word manually, please check the [Create a Template](https://support.microsoft.com/en-us/word/save-a-word-document-as-a-template) article in the Microsoft Documentation

## FAQ

1. **Q:** How do I create a Mail Merge template programmatically in C++?  
   **A:** Use the `DocumentBuilder` class to build a new `Document`. Insert static text with `Write` or `Writeln`, add merge fields with `InsertField`, and start new paragraphs with `InsertParagraph`. After building the template, save it (e.g., `builder->get_Document()->Save(u"Template.docx");`). The saved file can then be used as the template for `MailMerge::Execute`.

2. **Q:** How can I insert an image during a Mail Merge operation?  
   **A:** Implement a custom `IFieldMergingCallback` and handle the `ImageFieldMergingArgs` in its `ImageFieldMerging` method. Set the image file name (`ImageFieldMergingArgs::set_ImageFileName`) and optionally adjust `get_ImageWidth()` and `get_ImageHeight()`. Register the callback with `MailMerge::set_FieldMergingCallback`.

3. **Q:** What is the easiest way to add check boxes or HTML content with Mail Merge?  
   **A:** Implement `IFieldMergingCallback`. `FieldMergingArgs::set_Text` inserts plain text, which is enough for a check box character (e.g., `u"\u2610"` for an empty box). For HTML, move a `DocumentBuilder` to the field in `FieldMerging` with `MoveToMergeField(args->get_DocumentFieldName())`, call `InsertHtml`, and set `args->set_Text(u"")`.

4. **Q:** How can I customize the font and paragraph formatting of merged text?  
   **A:** A `Field` has no font or paragraph formatting of its own. Inside `IFieldMergingCallback::FieldMerging`, move a `DocumentBuilder` to the field and insert the text with the formatting you need, e.g., `builder->MoveToMergeField(args->get_DocumentFieldName()); builder->get_Font()->set_Size(12); builder->get_ParagraphFormat()->set_Alignment(ParagraphAlignment::Center); builder->Write(System::ObjectExt::ToString(args->get_FieldValue()));`. These changes affect the inserted text for that specific merge field.

5. **Q:** Do I need to set a license before using Mail Merge in C++?  
   **A:** You can run mail merge in evaluation mode. Apply a valid license with `License::SetLicense` before document processing to remove evaluation restrictions.