GenericSearch adds a ModelBinder to the MVC pipeline which is responsible for activating its relevant properties before passing the context over to the next model binder in the pipeline. By default, these would include:

* Any property type implementing `ISearch`
* Sorting properties
* Pagination properties

The following priority is used when activating `ISearch` type properties:
1. Factory method set via `ActivateUsing(Func<ISearch> factoryMethod)`
2. Activator type set via `ActivateUsing(Func<IServiceProvider, ISearchActivator> activator)`
3. Activator type set via `ActivateUsing<TActivator>()` or `ActivateUsing(Type activatorType)`
4. Constructor with single parameter of type string
5. Constructor with no parameters

Default values are respected when set either by using a `[DefaultValueAttribute]` or by calling the `DefaultValue()` Fluent API method.

After model binding is complete, the result will be cached for the duration of the request and used by GenericSearch when it needs a reference to the request model to perform an action but it hasn't been provided by the inputs, such as searching, sorting, paging, and redirecting POST requests to GET.