## Install the providers

First of all, install the NuGet package [`Altairis.ConventionalMetadataProviders`](https://www.nuget.org/packages/Altairis.ConventionalMetadataProviders).

**Important:** at time of writing, the package is in pre-release stage. Use the following command in Package Manager:

    Install-Package Altairis.ConventionalMetadataProviders -Pre

## Create the resource files

See [Creating Display Resource](Creating-Display-Resource), [Creating Validation Resource](Creating-Validation-Resource) and [Creating Binding Resource](Creating-Binding-Resource) for information on how to create resource files.

## Configure the providers

The configuration is done when calling the `AddMvc` method in `Startup.ConfigureServices`. 

The simplest initialization will use the `Resources.Display` resource for display metadata and default embedded resource files for validation and binding messages:

```cs
public void ConfigureServices(IServiceCollection services) {
    services.AddMvc(options => {
        options.SetConventionalMetadataProviders<Resources.Display>();
    });
}
```

> The default embedded resource files contains validation messages for all standard .NET validation attributes (like `[Required]`) and binding messages. See [Supported Languages](Supported-Languages) for more info.

If you want to specify custom resource file also for validation and binding errors, use different overloads to specify additional resource types, ie.:

```cs
public void ConfigureServices(IServiceCollection services) {
    services.AddMvc(options => {
        options.SetConventionalMetadataProviders<Resources.Display, Resources.Validation, Resources.Binding>();
    });
}
```
