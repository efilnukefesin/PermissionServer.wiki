# Flows

## Server Flow

The server flow is pretty straightforward: Client with valid identity places request at an endpoint. This Server asks the permission server instance, if the identity has the necessary right to get the requested resource.

## Client Flow

So on client side, there shouldn't be much more? Place nice error messages when a request return "not allowed" ;-) Or, like this implementation tries to, let's help the user by disabling things he can't do. This is realized by using WPF Commands and the CanExecute method asks for the permission. To keep things smooth, the permissions are cached locally and refreshed by interval. This does not imply a security issue as the server-side authorization is still real time.

```c#
private bool viewUsersCommandCanExecute()
{
    return this.permissionServerClient.May("GetUsers");
}
```

The Execute part is then just the navigation to the view:

```c#
private void viewUsersCommandExecute()
{
	bool? hasNavigated = this.navigationService?.Navigate("ViewUsersViewModel");
}
```

