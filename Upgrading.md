## Version 2.0

The upcoming version of Collins includes changes for database schema and production configuration. The upgrade requires you to make the changes prior to attempting to run the latest version.

Here we document some of the changes and new features

### User defined views

Monitoring configuration has been replaced by custom user configured views. An example of the change required to transition from monitoring configuration to custom views with the same result is, replacing

    monitoring {
      GenericFrame {
       urlTemplate = "https://icinga2.ewr01.tumblr.net/thruk/cgi-bin/status.cgi?host=%s"
      }
    }

by

    views {
      enabled = true
      frames = {
        monitoring {
          enabled = true
          title = "Monitoring"
          style = "width: 100%;height: 1200px;"
          script = """
            function isEnabled(inp) { 
              var obj = JSON.parse(inp);
              return ((obj.ASSET.TYPE === "SERVER_NODE") && ("HOSTNAME" in obj.ATTRIBS[0]));
            }

            function getUrl(inp) {
              var obj = JSON.parse(inp);
              return "https://icinga2.ewr01.tumblr.net/thruk/cgi-bin/status.cgi?host=" + obj.ATTRIBS[0]["HOSTNAME"];
            } 
          """
        }
      }
    }

While the new configuration looks more complicated it provides for greater flexibility. The script element is written in Javascript and requires the implementation of 2 functions `isEnabled` and `getUrl` which are passed in a JSON object representing an Asset. This allows for monitoring frames to be defined for Asset of types other than `SERVER_NODE`. For an additional example please take a look at the [views_reference.conf](https://github.com/tumblr/collins/blob/master/conf/reference/views_reference.conf)

### Provisioner Configuration

New configuration [parameter](https://github.com/tumblr/collins/blob/master/conf/reference/provisioner_reference.conf#L33) `checkCommandTimeout` and `commandTimeout` have been added.


