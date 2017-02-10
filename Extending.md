# Extending

## `dotx.file`

Use the `dotx.file` parameter to provide an alternative Word template file. See [Templates](Templates) for conventions the template file must follow.

To change the Word style to DITA element mapping, override `document.xsl` property with a stylesheet that changes the mappings in `block-style` and `inline-style` modes. See `docx/word/document.xsl` for example.