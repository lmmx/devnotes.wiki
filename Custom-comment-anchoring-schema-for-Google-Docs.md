I'm trying to tackle the same problem as posed in [this question](http://stackoverflow.com/questions/23498275/creating-anchored-comments-programmatically-in-google-docs) and think the problem lies with trying to use seemingly plain-text designed anchors for Google Docs, which is not plain-text.

> Anchors are tied to different regions for different types of files, and apps should support regions that make sense for the file types they manipulate. For example, anchoring comments to line numbers makes sense for plain text documents, while anchoring them to a horizontal and vertical position makes more sense for images.

I think what's going unsaid here is that there's no example been given for how to write an anchor for Google Docs: images and plain-text are only subsections of Google Docs, so seemingly a new class of region would be required (NB the comment schemes described are for any file accessed with Drive, so no specific consideration to Google Docs even though that's presumably their most common point of use).

None of the listed [supported region classifiers](https://developers.google.com/drive/web/manage-comments#supported_region_classifiers) seem appropriate:

* `rect` - a rectangle in a two dimensional image.
* `page` - a page number in a pdf or tiff or other document with pages. Should also be used for documents with page-like elements. Eg. sheet (for spreadsheets), slide, layer etc.
* `time` - a duration of time in a video or other document with a time dimension.
* `txt` - a range of text
   * could not be used on for example [inline images](https://developers.google.com/apps-script/reference/document/inline-image).
    <blockquote>See also: [`Enum Attribute`](https://developers.google.com/apps-script/reference/document/attribute)</blockquote>
* `line` - a specific line in a text file or any files with lines in it
   * comments are not attached to entire lines (and this also failed when I tested it with Google Docs, leaving unanchored comments)
* `matrix` - a  location in a matrix-like structure. Useful for defining row and columns in spreadsheet documents, or any other documents which have a row/column structure