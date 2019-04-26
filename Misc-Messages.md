# `sts/progress` notification
Notifies client to show operation progress.
```
interface ProgressParams {
 id: string; // Message id
 statusMsg: string; // Progress status message to show in the UI
}
```

# `sts/moveCursor` notification
Notifies client to moves the cursor position in the document.
```
interface ProgressParams {
 uri: string; // Document URI
 position: Position; // New cursor position in the document (LSP Position)
}
```

# `sts/highlights` notification
Sends the data about CodeLenses to show in opened editors for documents. LSP has a CodeLens request message: `textDocument/codeLens`. The difference is that LSP's message is a request while in STS4 protocol extension it is a notification which may result for example from a 3rd party process data, e.g. number of method invocations at runtime. 
```
interface HighlightParams {
 doc: VersionedTextDocumentIdentifier; // document id (VersionedTextDocumentIdentifier type is defined in LSP)
 codeLenses: CodeLens[]; // CodeLenses for the document (CodeLens type defined in LSP)
}
```