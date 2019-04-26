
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

