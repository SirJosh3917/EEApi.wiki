# BuildWrapper

**Inherits [Wrapper](https://github.com/SirJosh3917/EEApi/wiki/Meet-the-Wrappers)**

**Consider seeing [Build](https://github.com/SirJosh3917/EEApi/wiki/Build)**

## About Class

Build Wrapper gets it's information from the [/](https://ee-api.lrussell.net/) part of Lrussell's API.

>https://ee-api.lrussell.net/

| Properties | Class Type | Purpose |
|:---------- |:----------:| -------:|
| HostName   | string     | The name of the host being used to serve API requests
| BuildDate  | DateTime   | The date of the EE Api build ( used as version information )
| Uptime     | TimeSpan   | The amount of time the API has been up for concurrently
| Time       | DateTime   | The time it is for the server when it received your request.