## Install the providers

First of all, install the NuGet package [`Altairis.ConventionalMetadataProviders`](https://www.nuget.org/packages/Altairis.ConventionalMetadataProviders).

**Important:** at time of writing, the package is in pre-release stage. Use the following command in Package Manager:

    Install-Package Altairis.ConventionalMetadataProviders -Pre

## Create the resource files

See [Creating Display Resource](Creating-Display-Resource) and [Creating Validation Resource](Creating-Validation-Resource) for information on how to create resource files.

## Configure the providers

The configuration is done when calling the `AddMvc` method in `Startup.ConfigureServices`. 

The simplest initialization will use the `Resources.Display` resource for display metadata and default embedded resource file for validation messages:

```cs
public void ConfigureServices(IServiceCollection services) {
    services.AddMvc(options => {
        options.SetConventionalMetadataProviders<Resources.Display>();
    });
}
```

> The default embedded resource file contains validation messages for all standard .NET validation attributes (like `[Required]`). At time of writing it's available in English and Czech languages. Pull requests for other translations are welcome, see [`DefaultValidationMessages.*.resx`](https://github.com/ridercz/Altairis.ConventionalMetadataProviders/tree/master/Altairis.ConventionalMetadataProviders/Resources).

If you want to specify custom resource file for both display and validation metadata, use different overloads to specify additional resource types.