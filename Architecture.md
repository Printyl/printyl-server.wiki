# Architecture

Printyl was developed with extensions and further feature additions in mind.
That's why we've chosen a modular architecture based on Golang and Docker.
This architecture contains of the server itself and a LaTeX instance.

## Docker Compose

Taking a look into the Docker compose file gives you an overview over the basic parts: Go server and LaTeX instance.
We use `texlive/texlive:latest` as LaTeX instance.
The TeX Live container is not mandatory for Printyl to run, however it is the most simple setup.