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
2. The Proxy server that hosts the Dashboard and routes any other web requests to the correct integration.

The Supervisor uses .Net's Generic host builder to start itself by adding 2 extension methods: `ConfigureSupervisorHost`, `ConfigureSupervisorWebHostDefaults`. These 2 extension methods setup the required services and web server. 

Currently configure supervisor host is mostly just setting up the required services in the service provider, the main logic comes from adding `IntegrationInitializationHostService` as a hosted service. 

Currently the web server portion uses HttpSys to allow the sharing of port 80 with other applications on the device, this means that it is only supported on windows devices. The `ConfigureSupervisorWebHostDefaults` exposes the `IMvcBuilder` to configure just to allow for Application parts to be added (E.G The Dashboard).

### Loading Integrations

The `IntegrationInitializationHostService` is what actually loads in the Integrations and starts them up. It uses an IntegrationProvider to find the actual integrations. 
The current one searches recursively in the path provided inside the configuration 'Mifs:IntegrationPath' for any kind of 'appsettings.json' files. The appsettings of integrations requires both a name and entry assembly.

### Integration Registrar

Before an integration can be started, it must be registered with the Integration Registrar. This is so we can have failed/stopped integrations show up on the dashboard. 

The registrar mostly just manages integrations being added/removed. On top of that though, it adds a file watcher to each integration so that a IntegrationFilesModified event can be emitted. 

### Integration Host Manager

The `IntegrationHostManager` is what actually starts and managers the Host containers for all the integrations. 

Each host that is created uses a custom `AssemblyLoadContext` so each integration can have its own dependencies. 
The `IntegrationAssemblyLoadContext` will first look in the folder that the integration was loaded from for the assembly and use that one, otherwise it'll fall back to any dependency inside Supervisors Load Context.

**Note**: Becuase it uses the `IHostBootstrap` interface to setup the integrations, each integration cannot have a custom version of `Mifs.Integration.dll`. If this is something that is required, a new shared project can be added just to contain that class.

### Proxying

To proxy from the Supervisor to the Integrations, there is a singleton ProxyRouteCollection that contains the mapping from IntegrationName -> port.
The current way it determines the Integration name is with the `HeaderIntegrationProxyRouter`, but this can be changed with different IProxyRouter implementations.

***

# TODO

### Logging

Currently the only logging that exists is console logging using Serilog. This should be properly expanded to have a central proper logging location as well.

### Dashboard

I was wrestling with getting Mvc Views to even work with Mifs, it seems like all the tooling around it is baked into the SDK's, so having the standard/Service SDK seemed to cause issues as well. That's why I had to add the `AddRazorApplicationPart` extension method. A Razor SDK project gets split into 2 assemblies: <assemblyName>.dll and <assemblyName>.Views.dll. `AddRazorApplicationPart` looks specifically for the Views dll.

There might be a nicer way to do this though, and potentially even get something like blazor to work instead of using MVC. I didn't really get far into making the actual dashboard, spent most of the time figuring out how to just get razor pages added from a separate assembly. 
