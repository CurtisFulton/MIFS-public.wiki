# Overview

### Supervisor

The supervisor project manages all the logic needed to load in Integrations at runtime. Each integration gets its own `IHost` and `AssemblyLoadContext` to provide the best isolation from each other without having separate processes.

The supervisor also manages proxying all web requests to the correct integration through a single endpoint, rather than each integration requiring a specific endpoint.

### Supervisor Dashboard

The dashboard is something that can be added to the Supervisor to make managing the currently running integrations possible. This project is a `Microsoft.NET.Sdk.Razor` project to allow for MVC views to be generated. 


***

# Implementation Details

### Starting the Supervisor

There are 2 parts to the Supervisor. 

1. The core part which actually searches for the integrations and creates the hosts for them.
2. The Proxy server that hosts the Dashboard and routes any other traffic to the correct integration.


***

# TODO

### Logging

