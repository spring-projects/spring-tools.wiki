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
# `sts/javadoc` request
Request sent to the client from the STS LS to get javadoc content in Markdown format for a Java artifact (type, method, field, etc)
#### Request
- method: `sts/javadoc`
- params: `JavaDataParams` defined as follows:
```
interface JavaDataParams {
  projectUri: string; // Java project URI
  bindingKey: string; // Java artifact binding key which is "binary name" of the artifact, e.g. for java.util.List it is Ljava/util/List;
  lookInOtherProjects: boolean; // If type cannot be found in the project specified by the URI look in the whole workspace
}
```
#### Response
- result: `MarkupContent` defined by LSP

