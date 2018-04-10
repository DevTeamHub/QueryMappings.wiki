There are a few simple steps to start using QueryMappings:
* Describe mappings in instances of IMappingsStorage interface. 
* Register mappings using MappingsConfiguration class
* Apply mappings using AsQuery method

### 1. Describe mappings by implementing IMappingsStorage interface.

All mappings should be described in Setup method of IMappingsStorage class.
Just implement IMappingsStorage interface method Setup and call MappingsList.Add method inside of it to add new mappings.
Every mapping is just a simple Expression that describes how we need to map one model to another:

```C#
    public class AddressMappings : IMappingsStorage
    {
        public void Setup()
        {
            MappingsList.Add<Address, AddressModel>(x => new AddressModel
            {
                Id = x.Id,
                BuildingNumber = x.BuildingNumber,
                City = x.City,
                State = x.State,
                Country = (Countries)x.Country,
                Street = x.Street,
                ZipCode = x.ZipCode
            });
        }
    }
```
### 2. Register mappings using MappingsConfiguration class

Just pass into method list of assemblies where your IMappingStorage implementations are located:
```C#
MappingsConfiguration.Register(typeof(AddressMappings).Assembly);
```
### 3. Apply mappings using AsQuery method

Library provides IQueryable extension method - AsQuery. Use it to apply mapping on IQueryable instance:
```C#
IQueryable<Address> query = ...
var models = query.AsQuery<Address, AddressModel>().ToList(); 
```

