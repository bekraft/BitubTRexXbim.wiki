## Exporting IFC model

### Using Scene schemata
A scene model is an extraction of the component meshes and the model hierarchy. It is
meant to be a lightweight import for visualization purposes.

```
var loggerFactory = ...
using (var store = IfcStore.Open(fileName))
{
    var exporter = new IfcSceneExporter(new XbimTesselationContext(loggerFactory), loggerFactory);
    exporter.Settings = settings;

    var result = await exporter.Run(store);
}
```

To export the extracted scene into JSON or binary protobuf follow the [Google Protobuf documentation](https://developers.google.com/protocol-buffers).

```
using (var jsonStream = File.CreateText($"{Path.GetFileNameWithoutExtension(fileName)}.json"))
{
    var json = formatter.Format(result.Scene);
    jsonStream.WriteLine(json);
    jsonStream.Close();    
}
```
