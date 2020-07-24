# Registering GenericSearch services

## 1. Recommended method
```c#
services.AddDefaultGenericSearch(typeof(Startup).Assembly);
```
Adds all GenericSearch services and registers `ListProfile` types from the provided assemblies. The following services will be added:

* Activators for built-in Search types
* Model Binder
* POST-Redirect-GET Action Filter
* Transfer Values Action Filter

