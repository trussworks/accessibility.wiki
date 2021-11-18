# File input
`<input  type="file">` elements let the user choose one or more files from their device storage. Once chosen, the files can be uploaded to a server using form submission.

## Single file input
A file input that accepts a single file is the simplest implementation. Each `<input type”file”> should have a <label>`. Associate the two by matching the `<label>`’s for attribute to the `<input>`’s id attribute. Additionally, the file input should include text that announces what file types are accepted by the input. Also make sure to use the `accept`  attribute.