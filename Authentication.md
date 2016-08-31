# Configure Authentication

//TBD

## EntityServices does not support authentication out-of-the-box

By default calling of Entity Services does not take setting `Sitecore.Services.AllowAnonymousUser` into account. I have registered a ticket to Sitecore Customer Services and there was a workaround created.  

One more workaround is to create your own Authorization Filter by adding the class inherited from `AuthorizationFilterAttribute`, implementing the logic there and registering of that class in `<filters>...</filters>` section of `Sitecore.Services.Client.config`. See for example class `CustomSecurityPolicyFilter` and its registration in `Sitecore.Services.Client.config` file, which is attached to the project.

>**Note:** Publishing of Visual Studio project may not copy the file `Sitecore.Services.Client.config` to your Sitecore solution. So, please update that config file with new filter manually.