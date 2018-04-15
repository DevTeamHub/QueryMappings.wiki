After you described mappings with help of MappingsList class and put all descriptions inside of Storage instances, you need to register your mappings.

Registration stage is the only stage that is using reflection, so registration should be done at the start of your application. During registration stage all mappings will be uploaded into memory and will be available during the whole application lifecycle.

To register all mappings you need to use method **Register** of **MappingsConfiguration** class. You need to provide all assemblies where yours **IMappingStorage** implementations are located.

```C#
MappingsConfiguration.Register(typeof(AddressMappings).Assembly, typeof(AppartmentMappings).Assembly);
```  

One of special features of QueryMappins library is to be able to inject Entity Framework context into some of your mappings. QueryMappings doesn't know anything about DI container that you are using, so you have to provide **ContextResolverFunction** if you want to be able to inject context in your mappings.

Let's assume that our EF Context implements IDbContext interface and registered with Autofac next way:
```C#
builder.RegisterType<RentalContext>().As<IDbContext>().Keyed<IDbContext>(ContextType.Rental).InstancePerRequest();
```
In this case we can provide the next **ContextResolverFunction**
```C#
ContextResolver<IDbContext>.RegisterResolver(type => _container.ResolveKeyed<IDbContext>(type));
```
 