# AdminApp

This chapter describes the flows and structure (or vice versa) of the included AdminApp.

## Scope

The scope of this app is to give a UI representation of all end points the Permission Server is providing, and giving a full set of configuration options. It is, of course, also a full-fledged client app using Identification and Authentication flows, as well as some nice little features like authentication based Navigation, authentication based Feature usage, some Messaging, MVVM and some other, hopefully interesting, stuff.

## Flow

Here we have a little flow description to give a glimpse overview of what we are doing here:

### Log in

When the app is started, the user is forced to log in. There is no way out but closing the window:

![AdminApp-Login](Resources/AdminApp-Login.png)

You can enter all known credentials, which are:

- admin - admin (full blown user with all rights)
- bob - bob (basically may see himself)
- alice - alice (basically may see himself)
- tom - tom (has no permissions but will be logged)
- bob2- bob2 (has no permissions but will be logged)

You can see some interesting things here, starting point in the code is (surprise, surprise) the App.xaml.cs:

````csharp
using AdminApp.Classes;
using AdminApp.ViewModels;
using BootStrapper;
using NET.efilnukefesin.Contracts.DependencyInjection.Enums;
using NET.efilnukefesin.Contracts.Mvvm;
using System;
using System.Collections.Generic;
using System.Configuration;
using System.Data;
using System.Linq;
using System.Threading.Tasks;
using System.Windows;

namespace AdminApp
{
    /// <summary>
    /// Interaction logic for App.xaml
    /// </summary>
    public partial class App : Application
    {
        protected override void OnStartup(StartupEventArgs e)
        {
            base.OnStartup(e);
            DiSetup.AdminApp();
            DiHelper.Register<INavigationPresenter, WpfNavigationPresenter>(Lifetime.Singleton);
            DiSetup.Initialize();
        }
    }
}
````

So you can see, we are depending on some Nuget packages:

- NET.efilnukefesin.Contracts.Mvvm

In the OnStartup event, we are setting up our Dependency Injection, and then we need to register a presenter for the Navigation (where to show the Views), which is platform, and in this case, even project-specific. After that, we Initialize some service configs, like end points to contact about several things. So far, so common.

The Main view is the MainWindow. Here we find a quite normal main window, taking care about the navigation, and so fort, which is having a default ViewModel, the LoginViewModel, which is responsible for showing us the very basic dialog above. 

As this App is using the NavigationService we can leverage Dependency Injection for the ViewModel, what is done in the c'tor:

````csharp
public LoginViewModel(IMessageBroker MessageBroker, INavigationService NavigationService, PermissionServer.SDK.Client PermissionServerClient, IIdentityService identityService, ISessionService sessionService, BaseViewModel Parent = null)
            : base(MessageBroker, Parent)
        {
            this.identityService = identityService;
            this.sessionService = sessionService;
            this.permissionServerClient = PermissionServerClient;
            this.navigationService = NavigationService;
            this.setupCommands();
        }
````

What we need for doing our work are the following components:

- a MessageBroker for sending and receiving messages around the app itself (useful for ViewModel to ViewModel loose coupled comms)
- an IdentityService for doing all the work around the basic IdentityServer we have in place
- a SessionService for handling all the Tokens
- a PermissionServer.SDK.Client for handling all the end point interaction with the PermissionServer Web API, so the main reason for this app to exist
- a NavigationService to navigate to the next view after a successful login

After pointering all these dependencies to internal properties, we set up our OK-Command, here we wire basically the CanExecute and the Execute:

````csharp
private bool okCommandCanExecute()
        {
            bool result = false;
            result = !string.IsNullOrWhiteSpace(this.Username) && this.SecurePassword?.Length > 0;
            return result;
        }
````

In the CanExecute, we only want the command to execute when a username and password has been entered - makes sense?

````csharp
private async void okCommandExecute()
        {
            this.IsProgressbarVisible = true;
            this.IsIdle = false;
            this.Hint = "Attempting to identify user and fetch permissions...";
            await this.loginAndFetchPermissions();
            this.IsIdle = true;
            this.IsProgressbarVisible = false;
        }
````

The Execute itself does some state setting for the user to see that there is something happening and then calling the following method:

````csharp
private async Task loginAndFetchPermissions()
        {
            bool couldFetchIdentity = await this.identityService.FetchIdentity(this.Username, this.SecurePassword);
            if (couldFetchIdentity)
            {
                this.permissionServerClient.AddAuthenticationHeader(this.sessionService.AccessToken);
                bool hasFetchedPermissionsSuccessully = await permissionServerClient.FetchPermissions();
                bool hasFetchedUserValuesSuccessfully = await permissionServerClient.FetchUserValues();
                if (hasFetchedPermissionsSuccessully)
                {
                    bool? hasNavigated = this.navigationService?.Navigate("UserInfoViewModel");
                    if (hasNavigated == true)
                    {
                        //send a signal to MainViewModel to show menu bar
                        this.SendMessage("ShowMenu");
                    }
                    else if (hasNavigated == false)
                    {
                        this.Hint = "Unfortunately, your user has been verified, but this app is not able to bring you to the next page. Please try again.";
                    }
                    else
                    {
                        this.Hint = "Unfortunately, your user has been verified, but this app is not able to bring you to the next page as something weird has happened. Please try again.";
                    }
                }
                else
                {
                    this.Hint = "Unfortunately, you are not authorized to progress.";
                }
            }
            else
            {
                this.Hint = "Unfortunately, the identity of the user could not be fetched.";
            }
        }
````

This may be a bit complex but we are 

1. Fetching the user's identity
2. using that identity (JWT token, Bearer) to visit the Permission Server and get the user's permissions
3. additionally, we are getting a list of user specific values which can be used later on
4. Then we are navigating to the initial view, the UserInfoView (via it's ViewModel)
5. We notify the MainViewModel to show the Menu right now by sending a trigger message
6. we try to give the user descriptive messages if one step fails

And that was basically the Login process :-)

### Enabling / Disabling Navigation items

tbd

### Enabling / Disabling UI elements

tbd