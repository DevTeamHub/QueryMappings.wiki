Query Mapping is a mapping type that injects EF Context into mapping expression, so you can write more advanced and optimized queries.

Query mapping is a function that takes 2 input arguments: source IQueryable instance and injected instance of EF Context. Returned expression describes how one model can be mapped to another model. 

**ContextResolverFunction** should be registered to make it possible to inject EF Context. Please see how to register **ContextResolverFunction** [here](https://github.com/DevTeamHub/QueryMappings/wiki/Registration).

```C#
MappingsList.Add<Appartment, AppartmentReviewsModel, IDbContext>((query, context) =>
    from appartment in query
    join review in context.Set<Review>() on new { EntityId = appartment.Id, EntityTypeId = (int)EntityType.Appartment }
                                         equals new { EntityId = review.EntityId, EntityTypeId = review.EntityTypeId }
                                         into reviews
    select new AppartmentReviewsModel
    {
        Id = appartment.Id,
        Number = appartment.Number,
        Reviews = reviews.Select(review => new ReviewModel
        {
            Id = review.Id,
            EntityId = review.EntityId,
            EntityType = (EntityType)review.EntityTypeId,
            Rating = review.Rating,
            Comments = review.Comments
        }).ToList()
    });
```
In previous example context of type IDbContext will be injected in mapping function. Assuming that we are using Autofac as IoC container, ContextResolverFunction can be registered next way:
```C#
ContextResolver<IDbContext>.RegisterResolver(type => _container.ResolveKeyed<IDbContext>(type));
```
You can apply Query Mapping to a query by using one of AsQuery overloads:
```C#
IQueryable<Appartments> query = ...;
var list = query.AsQuery<Appartment, AppartmentReviewsModel, IDbContext>(ContextType.Rental).ToList();
```
The important note is that context type is a required argument in this version of AsQuery method. You can have multiple contexts registered in your application, both implementing IDbContext interface, but registered with different keys. In Autofac this registration will look like:
```C#
builder.RegisterType<RentalContext>().As<IDbContext>().Keyed<IDbContext>(ContextType.Rental);
builder.RegisterType<SecurityContext>().Keyed<IDbContext>(ContextType.Security);
``` 
Different contexts registered with different keys and **ContextResolverFunction** gets context key as an input argumen, so it will resolve context using passed into AsQuery method context key and will inject correct type of EF Context.

Even if application has only one context, context key is required argument.