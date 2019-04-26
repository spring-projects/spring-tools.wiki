# `sts/progress` notification
Notifies client to show operation progress.
```
interface ProgressParams {
  readonly id: string; // Message id
  readonly statusMsg: string; // Progress status message to show in the UI
}
```

# `sts/moveCursor` notification
Notifies client to moves the cursor position in the document.
```
interface ProgressParams {
  readonly uri: string; // Document URI
  readonly position: Position; // New cursor position in the document (LSP Position)
}
```