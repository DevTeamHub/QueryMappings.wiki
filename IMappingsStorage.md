Before you can start using mappings you need to described them and register them.

MappingsList class is used to describe mappings. You can use its Add method to describe new mapping:
```C#
MappingsList.Add<Address, AddressModel>(x => new AddressModel
            {
                Id = x.Id,
                BuildingNumber = x.BuildingNumber,
                City = x.City,
                State = x.State,
                Country = (Countries) x.Country,
                Street = x.Street,
                ZipCode = x.ZipCode
            });
```
  