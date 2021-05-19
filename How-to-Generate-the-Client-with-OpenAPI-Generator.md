# Generating Clients with OpenAPI Generator
This document serves to outline the process of generating a client for an API based on an OpenAPI specification.

## Useful Tools
- [Swagger Editor](https://editor.swagger.io/) can be used to convert JSON OpenAPI specifications to the appropriate YAML format for the generator to consume.

## Prerequisites
To generate a new client, you'll need to ensure you have a [JDK](https://www.oracle.com/java/technologies/javase-downloads.html) and [OpenAPI Generator](https://openapi-generator.tech/) installed.

## Getting Started
To generate the client, create a directory and navigate into it. You then simply need to run the following command
```bash
$ openapi-generator generate -i api-documentation.yaml -g go
```

Where `api-documentation.yaml` is the OpenAPI specification and `go` is the language in which you want the client to be generated.

