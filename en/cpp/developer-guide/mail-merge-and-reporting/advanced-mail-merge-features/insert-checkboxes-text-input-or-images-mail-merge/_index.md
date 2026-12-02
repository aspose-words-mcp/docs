---
title: Insert Checkboxes, Text Input or Images during Mail Merge
second_title: Aspose.Words for C++
articleTitle: Insert Checkboxes, Text Input, or Images
linktitle: Insert Checkboxes, Text Input, or Images
description: "Insert checkboxes or text input fields during Mail Merge using C++. Also insert images from a Database during Mail Merge in C++."
type: docs
weight: 40
ai_search_scope: words_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
ai_search_fast_endpoint: "https://docsearch.api.aspose.cloud/search"
url: /cpp/insert-checkboxes-text-input-or-images-mail-merge/
timestamp: 2024-01-27-14-07-04
---

{{% alert color="grey" %}}

## Purpose Summary

This page describes how to insert checkboxes, text inputs, or images during mail merge.

{{% /alert %}}

The merge engine takes a document as input, looks for `MERGEFIELD` fields in it, and replaces them with the data obtained from the data source. Typically, plain text and HTML are inserted, but Aspose.Words users can also generate a document that handles more unusual scenarios for Mail Merge fields.

Powerful Aspose.Words functionality allows you to extend the Mail Merge process:

- insert checkboxes and text input form fields into the document during a mail merge
- insert images from any custom storage (files, BLOB fields, etc.)

## Insert Checkboxes and Text Input during Mail Merge

Sometimes it is necessary to perform a Mail Merge operation so that not text is substituted in the merge field, but a checkbox or text input field. Even though this is not the most common scenario, it is very handy for some tasks.

The following screenshot of a Word document shows a template with merge fields:

<img src="insert-checkboxes-html-or-images-during-mail-merge-1.jpeg" alt="insert-checkboxes-or-images-mail-merge-aspose-words" style="width:600px"/>

This screenshot of the Word document below shows the already generated document:

<img src="insert-checkboxes-html-or-images-during-mail-merge-2.png" alt="insert-checkboxes-html-or-images-mail-merge-aspose-words" style="width:600px"/>

{{% alert color="primary" %}}

Note that some fields were replaced with plain text, some fields were replaced with checkbox form fields, and the `Subject` field was replaced with a text input field.

{{% /alert %}}

The following code example shows how to insert checkboxes and input text fields into a document during a mail merge:

{{< gist "aspose-words-gists" "ddccf77b5913aa75ccc9ddbc0b9b0937" "mail-merge-form-fields.h" >}}

{{< gist "aspose-words-gists" "e6cbe9c284f1ab7f49d25fe24a7de4dd" "handle-merge-field.h" >}}

## Insert Images during Mail Merge

When performing a Mail Merge operation, you can insert images from the database into the document using special image Mail Merge fields. The image Mail Merge field is a merge field named Image:MyFieldName.

### Insert Images from a Database

During a mail merge, when an image Mail Merge field is encountered in a document, the `ImageFieldMerging` method of the callback registered with [set_FieldMergingCallback](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/mailmerge/set_fieldmergingcallback/) is called. You can implement this method to return a filename, stream, or image object to the Mail Merge engine so it can be inserted into the document.

The following code example shows how to insert images stored in a database BLOB field into a report:

{{< gist "aspose-words-gists" "533914df569fd0a1003bec94eff1d505" "mail-merge-image-from-blob.h" >}}

{{< gist "aspose-words-gists" "533914df569fd0a1003bec94eff1d505" "handle-merge-image-field-from-blob.h" >}}

### Set Image Properties during Mail Merge

While merging an image merge field, you may sometimes need to control various image properties, such as [WrapType](https://reference.aspose.com/words/cpp/aspose.words.drawing/wraptype/).

Use [ImageFieldMergingArgs](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/imagefieldmergingargs/) to set the image width and height. For properties such as wrapping, create an image shape and pass it to [set_Shape](https://reference.aspose.com/words/cpp/aspose.words.mailmerging/imagefieldmergingargs/set_shape/).

The following code example shows how to set various image properties:

{{< gist "aspose-words-gists" "e6cbe9c284f1ab7f49d25fe24a7de4dd" "mail-merge-image-field.h" >}}

{{< gist "aspose-words-gists" "e6cbe9c284f1ab7f49d25fe24a7de4dd" "image-field-merging-handler.h" >}}

{{< gist "aspose-words-gists" "e6cbe9c284f1ab7f49d25fe24a7de4dd" "data-source-root.h" >}}

## FAQ

1. **Q:** How do I insert a checkbox form field during a mail merge in C++?  
   **A:** In `IFieldMergingCallback::FieldMerging`, move a `DocumentBuilder` to the current field with `MoveToMergeField(args->get_DocumentFieldName())`. This overload removes the merge field. Call `InsertCheckBox` at that position.

2. **Q:** How can I insert a text input form field during a mail merge?  
   **A:** Move the builder to the merge field in `FieldMerging`, then call `InsertTextInput` with the form field name, `TextFormFieldType::Regular`, and the desired default text.

3. **Q:** How do I insert images from a database using mail merge?  
   **A:** Use an image merge field named `Image:FieldName`. In `ImageFieldMerging`, pass a stream containing the image bytes to `ImageFieldMergingArgs::set_ImageStream`.

4. **Q:** How can I control image size or wrap type when inserting images via mail merge?  
   **A:** For size alone, use the image width and height on `ImageFieldMergingArgs`. For wrapping, create and populate an image `Shape` in `ImageFieldMerging`, call `set_WrapType`, and pass it to `args->set_Shape(shape)`.

5. **Q:** How do I apply an Aspose.Words license in a C++ application to avoid evaluation limitations?  
   **A:** Create an instance of `Aspose::Words::License`, then call `SetLicense` with the path to your `.lic` file, e.g., `auto license = System::MakeObject<Aspose::Words::License>(); license->SetLicense(u"Licenses/Aspose.Words.CPP.lic");`. Place this code before any document processing to ensure the license is active.