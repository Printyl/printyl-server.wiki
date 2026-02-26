Printyl was developed with extensions and further feature additions in mind.
That's why we've chosen a modular architecture based on Golang and Docker.
This architecture contains of the server itself and a LaTeX instance.

```mermaid
---
title: Architecture Printyl Server
---
flowchart LR
    server[Printyl Server]
    latex[LaTeX Instance]

    server <--> latex
```

The server is used as middleware between client and remote LaTeX instance.
It contains of predefined templates that can be received by a client over a REST API.
The client sends filled fields back to the server and receives a compiled LaTeX file.

## Use Cases

Key advantages of Printyl are:

1. Central hosted templates
    * Available on every client
    * Perfect for company templates
2. LaTeX compilation on server
    * No client LaTeX installation needed
3. Uses LaTeX
    * Use math expressions
    * Powerful PDF creation

## The Server Architecture

The server contains of a REST API and a form parser.
Following diagram shows a schematic diagram how these two elements communicate.

```mermaid
sequenceDiagram
    participant a as API
    participant fp as Form Parser
    participant Filesystem@{ "type" : "database" }

    a ->> fp: set variables
    a ->> fp: compile request
    activate fp
    fp ->> Filesystem: PDF file
    fp -->> a: filename
    deactivate fp
```

For security reasons

## Security Concerns

LaTeX enabled Shell access.
This leads to possible LaTeX-injections.
Following fixes could solve this issue:

* Use Docker environment (Condition: container escape not possible)
* Disabling LaTeX Shell access using `--no-shell-escape` flag (see [this stack overflow discussion](https://tex.stackexchange.com/questions/598818/how-can-i-enable-shell-escape))
* Use strong escaping to prevent injections

Another security concern that has to be considered is storing output files and transferring them only to document author client. Removing generated files after download and using strong authentication is required.

> **Note:** See [Documents](./Documents.md) for more information.

## Docker

Taking a look into the Docker compose file gives you an overview over the basic parts: Go server and LaTeX instance.
We use `texlive/texlive:latest` as LaTeX instance.
The TeX Live container is not mandatory for Printyl to run, however it is the simplest setup.

We use Docker to generate an isolated environment with shared volumes to store persistent data.
