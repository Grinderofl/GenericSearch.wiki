GenericSearch adds a ModelBinder to the MVC pipeline which is responsible for activating its relevant properties before passing the context over to the next model binder in the pipeline. By default, these would include:

* Any property type implementing `ISearch`
* Sorting properties
* Pagination properties

The following order is used when activating `ISearch` type properties:
1. 