Parameterized Query Mapping is a mapping type that injects EF Context into mapping expression and also takes input arguments, so you can use both (arguments and injected EF Context) in your expression. Parameterized Query Mapping is just a combination of [Parameterized Mapping](https://github.com/DevTeamHub/QueryMappings/wiki/Parameterized-Mapping) and [Qurty Mapping](https://github.com/DevTeamHub/QueryMappings/wiki/Query-Mapping), so please refer to according pages in the documentation to find more information.

Parameterized Query Mapping is a function that takes input arguments and returns function that takes 2 input arguments: source IQueryable instance and injected instance of EF Context. Returned expression describes how one model can be mapped to another model.
```C#
MappingsList.Add<Building, BuildingStatisticsModel, BuildingArguments, IDbContext>(args =>
{
    return (query, context) => 
        from building in query
        join review in context.Set<Review>() on new { EntityId = building.Id, EntityTypeId = (int)EntityType.Building }
                                             equals new { EntityId = review.EntityId, EntityTypeId = review.EntityTypeId }
                                             into reviews
        let address = building.Address
        select new BuildingStatisticsModel
        {
            Id = building.Id,
            Address = address.BuildingNumber + ", " + address.Street + ", " + address.City,
            AppartmentsCount = building.Appartments.Count(),
            Size = building.Appartments.Sum(app => app.Size),
            ResidentsCount = building.Appartments.SelectMany(app => app.Residents).Where(r => r.Age > args.TargetResidentsAge).Count(),
            AverageBuildingRating = reviews.Average(r => r.Rating)
        };
});
```
To apply this type of mapping to IQueryable you need to use last overload of AsQuery method:
```C#
IQueryable<Building> query = ...;
var arguments = new BuildingArguments { TargetResidentsAge= 18 };
var list = query.AsQuery<Building, BuildingStatisticsModel, BuildingArguments, IDbContext>(arguments, ContextType.Rental).ToList();
```