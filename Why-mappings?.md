Why do we need mappings at all?

Well, you may not need it it you have some small simple project that doesn't require a lot of maintenance and ability to make your code as much reusable as it is possible to improve development performance. 

But what if you have a lot of refactorings and your database structure changes quite often? What if you received some task for database optimization and you are going to refactor your database structure, but your business logic shouldn't be changed? Or if

In these cases you want to minify amount of code that you will need to change. So you may want to separate your Data Access layer and Business layer and use different models on both layers. Then, if your database structure has changed, you will need to rewrite logic of accessing data and probably change structure of you Data Access models (let's call them entities). But because your logic is located in separate Business Access layer and works with another layer of models, you want need to do any changes for business layer, and of course for all upper levels like service layer or presentation layer or whatever you want to call it. 

But to make this idea happen you will need to map your Entities on your Business Models.

Ok, but why bother and not just write some simple method like:

public MyModel1 ConvertEntity1ToModel1(Entity1 entity) 
{
   return new MyModel1
   {
    ....
   }
}

public MyModel2 ConvertEntity2ToModel2(Entity2 entity) 
{
   return new MyModel2
   {
    ....
   }
}

Well, it will work. But there is one problem with this code: it's not generic. Why is it problem? If you are not going to build some reusable functionality above this code then there is no actually any problem. But what if on your business layer you have some repetitive logic that you are doing for most of your business logic, let's say: .....

You can use callback with your function and push this callback into method. But what if your method needs 3 comversions:.... You will have to put 3 different callbacks into this method. 

Let's say later you are going to wrap this reusable method into some upper level another reusable method that will use 2 others mappings. You will have to sent into this method 5 different callback and have this chain of callbacks. It's a callback hell. 

What if we had some generic method TModel Convert<TEntity, TModel>(TModel entity) that just knows how to convert your entity to model? In this case we will avoid callback hell and use all power of generic methods. Well, unless this method using reflection inside, but we are not going to do it. 

QueryMapping library provide this interface and doesn't use reflection inside.

Ok, that's fine, but the same API is provided by Automapper, isn't it? Yes, that's true. Automapper provides great generic interface, but Automapper has a few other drawbacks:
 - overcoplicated API (comparisons)
 - not strongly typed conversions (like javascript) (changed type in database no compilcation error) (what sense to use it at all?)
 - reflection inside
  - not oriented to IQueryable (can't use context) (object-object mapper )
  - can't send arguments

So is it Automapper replacement? No, it's definitely not. AutoMapper just have a little bit other direction and authors of this library were thinking about some improvements in direction of strongly-typed mappings, without reflection and with additional integration with IQueryable interface and Entity Framework. 

Automapper is the solution for any type of mappings, it's independent from IQueryable, so it's wide range solution. QueryMappings is more узкое specialized solution oriented on Entity Framework.  
   