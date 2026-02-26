Printyl's API is minimal to match pre-defined requirements (see [architecture](/Architecture.md)).

> **Note:** This wiki page does not cover all API functionalities.
> See the OpenAPI specification for more information.

Following section shows an example communication between server and client.

## Communication Example

The following diagram is used for overview only, real requests/responses can differ!

A client wants an overview over all available documents on the server.
After receiving them with id, name and short description, the user selects to fill the form.  
The client requests the form and the user fills it out.
Afterwards, the data is sent back to the server who starts a LaTeX compiling thread.
After a successful compilation, the client is able to download the compilated PDF file.

```mermaid
sequenceDiagram
    participant c as Client
    participant s as Server

    c ->> s: get documents
    s -->> c: documents list
    c ->> s: get form data
    s -->> c: form data for requested document
    c ->> s: filled form data, request copilation
    activate s
    s -->> c: process started
    c ->> s: get compilation status
    s -->> c: not finished
    c ->> s: get compilation status
    s -->> c: finished, download link
    deactivate s
    c ->> s: download file
    s -->> c: file
```