# Example Setup

Before running the code, we need to identify some Apps and adjust the configs:

## IdentityServer

This is pretty much basic, please use the following config (launchsettings.json):

````json
{
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": {
      "applicationUrl": "http://localhost:5000/",
      "sslPort": 0
    }
  },
  "profiles": {
    "IIS Express": {
      "commandName": "IISExpress",
      "launchBrowser": false,
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "SelfHost": {
      "commandName": "Project",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      },
      "applicationUrl": "http://localhost:5000"
    }
  }
}
````



## PermissionServer

The main permission server component, please use the following config (launchsettings.json):

````json
{
  "$schema": "http://json.schemastore.org/launchsettings.json",
  "iisSettings": {
    "windowsAuthentication": false, 
    "anonymousAuthentication": true, 
    "iisExpress": {
      "applicationUrl": "http://localhost:6008",
      "sslPort": 6009
    }
  },
  "profiles": {
    "IIS Express": {
      "commandName": "IISExpress",
      "launchBrowser": false,
      "launchUrl": "swagger/",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "PermissionServer": {
      "commandName": "Project",
      "launchBrowser": false,
      "launchUrl": "api/permissions",
      "applicationUrl": "https://localhost:6009;http://localhost:6008",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
````



## SuperHotFeatureServer

Just a demo, please use the following config (launchsettings.json):

````json
{
  "$schema": "http://json.schemastore.org/launchsettings.json",
  "iisSettings": {
    "windowsAuthentication": false, 
    "anonymousAuthentication": true, 
    "iisExpress": {
      "applicationUrl": "http://localhost:6010",
      "sslPort": 6011
    }
  },
  "profiles": {
    "IIS Express": {
      "commandName": "IISExpress",
      "launchBrowser": false,
      "launchUrl": "swagger/",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "SuperHotFeatureServer": {
      "commandName": "Project",
      "launchBrowser": false,
      "launchUrl": "swagger/",
      "applicationUrl": "https://localhost:6011;http://localhost:6010",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
````



## SuperHotOtherFeatureServer

Just a demo, please use the following config (launchsettings.json):

````json
{
  "$schema": "http://json.schemastore.org/launchsettings.json",
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": {
      "applicationUrl": "http://localhost:6012",
      "sslPort": 6013
    }
  },
  "profiles": {
    "IIS Express": {
      "commandName": "IISExpress",
      "launchBrowser": false,
      "launchUrl": "swagger/",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "SuperHotOtherFeatureServer": {
      "commandName": "Project",
      "launchBrowser": false,
      "launchUrl": "swagger/",
      "applicationUrl": "https://localhost:6013;http://localhost:6012",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
````

Now all the ports are set up.

## Configuration

When adjusting, please don't forget the StaticConfigurationService:

````csharp
using IdentityModel;
using Interfaces;
using NET.efilnukefesin.Implementations.Base;
using System;
using System.Collections.Generic;
using System.Text;

namespace Services
{
    public class StaticConfigurationService : BaseObject, IConfigurationService
    {
        #region Properties

        public Uri IdentityEndpoint { get; } = new Uri("http://localhost:5000/");
        public string IdentityUsername { get; } = "bob";
        public string IdentityPassword { get; } = "bob";
        //public string IdentityUsername { get; } = "admin";
        //public string IdentityPassword { get; } = "admin";
        public string IdentityClient { get; } = "ro.client";
        public string IdentityClientSecret { get; } = "511536EF-F270-4058-80CA-1C89C192F69A";
        public string IdentityScope { get; } = "openid profile api1";
        public Uri PermissionServerEndpoint { get; } = new Uri("http://localhost:6008/");
        public Uri SuperHotFeatureServerEndpoint { get; } = new Uri("http://localhost:6010/");
        public Uri SuperHotOtherFeatureServerEndpoint { get; } = new Uri("http://localhost:6012/");

        public TimeSpan PermissionBufferTime { get; } = TimeSpan.FromSeconds(30);
        public TimeSpan UserValueBufferTime { get; } = TimeSpan.FromSeconds(30);

        #endregion Properties

        #region Methods

        #region dispose
        protected override void dispose()
        {
            
        }
        #endregion dispose

        #endregion Methods
    }
}

````

The username and passwords for the Identity Server are just here as we have a little console test app.