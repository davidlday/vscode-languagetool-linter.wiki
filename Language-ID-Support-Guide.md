**This guide is a work in progress.**

Language ID support (i.e. Markdown, HTML, etc) is implemented using subpackages that implement [annotatedtext](https://www.npmjs.com/package/annotatedtext). This is done to prevent corrupting the extension with too many specifics of each languageId. It also allows the extension to interface with LanguageTool consistently using Annotated Text instead of relying on it to parse various languages. Even `plaintext` is passed to LanguageTool as annotated text to maintain consistency of code.

## Package Structure Overview

TBD

## Requesting A New Language ID

TBD

## Adding A Language ID

TBD



