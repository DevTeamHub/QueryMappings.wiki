There are a few simple steps to start using QueryMappings:
* Describe mappings by implementing IMappingsStorage interface
* Register mappings using MappingsConfiguration class
* Apply mappings using AsQuery extension method

### 1. Describe mappings by implementing IMappingsStorage interface.

All mappings should be described in Setup method of IMappingsStorage implementation.
Just implement **Setup** method and use **MappingsList** class to add new mappings.
Every mapping is just a simple Expression that describes how we want to map one model to another:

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

Just pass list of assemblies where your IMappingStorage implementations are located into **Register** method of **MappingsConfiguration** class:
```C#
MappingsConfiguration.Register(typeof(AddressMappings).Assembly);
```
### 3. Apply mappings using AsQuery extension method

Library provides IQueryable extension method - AsQuery. Use it to apply mapping to IQueryable interface:
```C#
IQueryable<Address> query = ...
List<AddressModel> models = query.AsQuery<Address, AddressModel>().ToList(); 
```

