## Binary format

The OpenLR binary format is the most common way to communicate location references.
Include the `openlr-binary` artifact in your project.

```xml
<dependency>
    <groupId>org.openlr</groupId>
    <artifactId>openlr-binary</artifactId>
    <version>${openlr.version}</version>
</dependency>
```

Create an instance of the `BinaryMarshaller`.
This is used to marshall location references to and from the binary format.

```java
BinaryMarshaller binaryMarshaller = new BinaryMarshallerFactory().create();
```

### Unmarshalling

Unmarshall a location reference from a byte array.

```java
byte[] bytes = {35, 4, 91, 99, 35, 70, -69};
GeoCoordinateLocationReference locationReference = binaryMarshaller.unmarshall(bytes, GeoCoordinateLocationReference.class);
```

It's also common that the binary message is expressed as a base 64 string.

```java
GeoCoordinateLocationReference locationReference = binaryMarshaller.unmarshall("IwRbYyNGuw==", GeoCoordinateLocationReference.class);
```

The above examples assume that the type of the location reference is known up-front.
Unmarshall to the base `LocationReference` type if the type is unknown.

```java
LocationReference locationReference = binaryMarshaller.unmarshall("IwRbYyNGuw==");
```

### Marshalling

Create a location reference to marshall.
Normally the encoder is responsible for creating location references.
This is just for the purpose of the example.

```java
LocationReferenceFactory locationReferenceFactory = new LocationReferenceFactory();
GeoCoordinateLocationReference locationReference = locationReferenceFactory.createGeoCoordinateLocationReference(new Coordinate(6.12699, 49.60727));
```

Marshall the location reference to a byte array.

```java
byte[] bytes = binaryMarshaller.marshall(locationReference);
```

Marshall the location reference to a base 64 string.

```java
String base64String = binaryMarshaller.marshallToBase64String(locationReference);
```

## Using a map

When using a map with the API you must implement the `MapReader` interface.
A `MapReader` is used by OpenLR to interface with your map.
Include the `openlr-map` artifact in your project.

```xml
<dependency>
    <groupId>org.openlr</groupId>
    <artifactId>openlr-map</artifactId>
    <version>${openlr.version}</version>
</dependency>
```

The `MapReader` returns instances of `Line` which are used during encoding and decoding.
A `Line` is a road element or part of a road element in the map.
Please see the [introduction to OpenLR](Introduction-to-OpenLR.md) for more details.

If you prefer not to implement your own `MapReader`, you can use the default map implementation that comes with the project.
Include the `openlr-map-impl` artifact in your project.

```xml
<dependency>
    <groupId>org.openlr</groupId>
    <artifactId>openlr-map-impl</artifactId>
    <version>${openlr.version}</version>
</dependency>
```

The default map implementation has support for an SQLite or PostgreSQL backend.
To import your map into one of these backends, please see the [section on importing your map](Importing-your-map.md).

### SQLite

Create a `MapReader` from an SQLite file.

```java
DefaultMap map = new DefaultMapFactory().createSqlite("/path/to/map.db");
DefaultMapReader mapReader = new DefaultMapReader(map);
```

### PostgreSQL

Create a `MapReader` from a PostgreSQL connection string.

```java
DefaultMap map = new DefaultMapFactory().createPostgres("jdbc:postgresql://localhost:5432/db?user=postgres&password=postgres");
DefaultMapReader mapReader = new DefaultMapReader(map);
```

### Custom data source

If you prefer not to use one of these backends, you can can implement your own `DefaultMapDataSource` to interface with a custom data source.
This interface includes a handful of data access methods that are used to create the map topology.

To create a `MapReader` from your custom data source.

```java
DefaultMapDataSource customDataSource = new CustomDefaultMapDataSource();
DefaultMap map = new DefaultMapFactory.create(customDataSource);
DefaultMapReader mapReader = new DefaultMapReader(map);
```

## Decoding

OpenLR decoding is the process of creating a location from a location reference.
Include the `openlr-decoder` artifact in your project.

```xml
<dependency>
    <groupId>org.openlr</groupId>
    <artifactId>openlr-decoder</artifactId>
    <version>${openlr.version}</version>
</dependency>
```

Create an instance of the decoder.

```java
Decoder decoder = new DecoderFactory().create();
```

Some location reference types require no map for decoding.
The properties of these location reference types are simply carried over to the location.
These are `GeoCoordinateLocationReference`, `CircleLocationReference`, `PolygonLocationReference`, `RectangleLocationReference` and `GridLocationReference`.

Decode a polygon location reference.

```java
PolygonLocationReference locationReference = binaryMarshaller.unmarshall("EwRbHSNGdQFiAA//XADz/64AJP9b/7U=", PolygonLocationReference.class);
PolygonLocation polygonLocation = decoder.decode(locationReference);
```

Other location reference types refer to points or paths on a road network.
A `MapReader` is required to decode these location reference types.
These are `LineLocationReference`, `PointAlongLineLocationReference`, `PointOfInterestWithAccessPointLocationReference` and `ClosedLineLocationReference`.

Decode a line location reference.

```java
LineLocationReference locationReference = binaryMarshaller.unmarshall("CwRfCyNCaBt9DP31AigbTg4=", LineLocationReference.class);        
LineLocation<DefaultMapLine> location = decoder.decode(locationReference, mapReader);
```

If map matching fails a `MapMatcherException` is thrown.

### Map matching

The decoder uses a map matcher to try to find the most likely path through a sequence of location reference points. 
The decoder is configured with a default map matcher.
The behaviour of this map matcher can be tuned with configuration settings.
Please see the [section on map matching](Map-matching.md) for more details on these settings.

Override the default map matcher configuration settings.

```java
DefaultMapMatcherConfig customMapMatcherConfig = new DefaultMapMatcherConfigFactory().create();
customMapMatcherConfig.setMaxDistance(100);
customMapMatcherConfig.setMaxBearingDifference(60.0);
```

Create a decoder using the overridden configuration settings.

```java
Decoder decoder = new DecoderFactory().create(customMapMatcherConfig);
```

If you require very custom map matching behaviour, you can implement your own `MapMatcher`. 

```java
MapMatcher customMapMatcher = new CustomMapMatcher();
Decoder decoder = new DecoderFactory().create(customMapMatcher);
```

## Encoding

OpenLR encoding is the process of creating a location reference from a location.
Include the `openlr-encoder` artifact in your project.

```xml
<dependency>
    <groupId>org.openlr</groupId>
    <artifactId>openlr-encoder</artifactId>
    <version>${openlr.version}</version>
</dependency>
```

Create an instance of the encoder.

```java
Encoder encoder = new EncoderFactory().create();
```

You can use the `LocationFactory` to create locations.
Create a line location from a sequence of lines.

```java
LocationFactory locationFactory = new LocationFactory();

List<DefaultMapLine> lines = Stream.of("+56760941-2", "+56760941-3")
        .map(mapReader::getLine)
        .map(Optional::get)
        .collect(Collectors.toList());

LineLocation<DefaultMapLine> location = locationFactory.createLineLocation(lines);
```

Encode the line location.

```java
LineLocationReference locationReference = encoder.encode(location);
```
