This class implementing a registry of controllers (i.e. [Controller](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Controller)) has a private final variable **controllers** that realises the registry as a map from strings to controllers, where strings are intended to be the names of the controllers.

Method **get** return the controller in the registry having a given name. If no controller in the registry has that name, then a NilController ([NilController](https://github.com/stark-tool/Bio-STARK/wiki/Class-NilController)) is returned.

Method **set** adds to the registry a new pair (name, controller).

Method **reference** returns a controller that refers to the one in the registry having a given name. 
