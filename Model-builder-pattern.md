## Model builder extensions

Xbim TREX adds some extension methods to handle IFC model modification.

### Simple build pattern

  Create and modify models by builder pattern:
  ```
    using (var ifcStore = IfcStore.Create(XbimSchemaVersion.Ifc4, XbimStoreType.InMemoryModel))
    {
        var builder = new Ifc4Builder(store, LoggingFactory);
        var site = builder.NewSite("A site");
        var buildingInSite = builder.NewBuilding("A hosted building");
        var storeyInBuilding = builder.NewStorey("A hosted storey");

        var globalPlacement = builder.NewLocalPlacement(new Xbim.Common.Geometry.XbimVector3D());
        var newWallInStorey = builder.NewProduct<IIfcWallStandardCase>(globalPlacement);
    }
  ```

  Builders are context sensitive. New products are hosted within the most recent spatial scope.
  To drop the most recent context, use
  ```
    builder.DropCurrentScope();
  ```
  If you like to create custom scopes (i.e. functional groups) use
  ```
    builder.NewScope(myIfcProductInstance)
  ```

### Adding properties and property sets

Create new instances by ```IfcStore``` extension:
 ```
    using(var ifcStore = IfcStore.Open(...))
    using(var tx = ifcStore.BeginTransaction(...))
    {
        var pSingletonSet = ifcStore.NewIfcPropertySet("My new set");
        var relation = ifcStore.NewIfcRelDefinesByProperties(pSingletonSet);

        foreach(var wall in ifcStore.Instances.OfType<IIfcWall>())
        {
            relation.RelatedObjects.Add(wall);
        }
        tx.Commit();
    }
 ```