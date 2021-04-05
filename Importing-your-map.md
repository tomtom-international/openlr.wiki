## Introduction

The project comes with a map implementation with support for either a
[SQLite](https://www.sqlite.org/index.html) or [PostgreSQL](https://www.postgresql.org/) backend.

A spatial extension is required by both backends for spatial queries.
SQLite requires the [SpatiaLite](https://www.gaia-gis.it/fossil/libspatialite/index) extension.
PostgreSQL requires the [PostGIS](https://postgis.net/) extension.

An importer tool is provided for importing your map data into one of these backends.
The tool creates the database schema, imports all junctions and road links and creates the necessary spatial indexes.

## CSV data format

The tool expects map data as CSV.
You should provide your map data in this format.

Junctions in the road network should be provided in a `junctions.csv` file.
This has the following columns:

- junction ID: the unique string ID of the junction
- geometry: the point geometry of the junction as a [WKB](https://en.wikipedia.org/wiki/Well-known_text_representation_of_geometry#Well-known_binary) hexadecimal string

Road links should be provided in a `links.csv` file.
This has the following columns:

- link ID: the unique string ID of the link
- start junction ID: the ID of the junction where the link begins
- end junction ID: the ID of the junction where the link ends
- direction: a number indicating the directionality of the link relative to the link geometry
  - 1: link goes in both direction
  - 2: link goes in just a forward direction
  - 3: link goes in just a backward direction
- functional road class: a number from 0-7 indicating the functional road class of the link
  - 0: FRC_0
  - 1: FRC_1
  - 2: FRC_2
  - 3: FRC_3
  - 4: FRC_4
  - 5: FRC_5
  - 6: FRC_6
  - 7: FRC_7
- form of way: a number from 0-7 indicating the form of way of the link
  - 0: UNDEFINED
  - 1: MOTORWAY
  - 2: MULTIPLE_CARRIAGEWAY
  - 3: SINGLE_CARRIAGEWAY
  - 4: ROUNDABOUT
  - 5: TRAFFIC_SQUARE
  - 6: SLIP_ROAD
  - 7: OTHER
- length: the length of the road link in meters
- geometry: the line string geometry of the link as a [WKB](https://en.wikipedia.org/wiki/Well-known_text_representation_of_geometry#Well-known_binary) hexadecimal string

An example of such CSV files can be found in the `data` directory of the project.
This can be used to try out the tool and as a template for creating your own files.

## Running the importer tool

The importer tool is attached as an executable JAR file to each release.
The file is named `openlr-map-importer-{version}.jar` and is Java 11 based.

### Importing to SQLite

To create and import into an SQLite file called `map.db` in the current directory.

```sh
java -jar openlr-map-importer-{version}.jar \
    --input.junctions=/path/to/junctions.csv \
    --input.links=/path/to/links.csv \
    --importer.type=sqlite \
    --importer.sqlite.url=jdbc:sqlite:map.db
```

### Importing to PostgreSQL

You must first create an empty database and install the PostGIS extension into the database.

Log into your PostgreSQL server.

```sh
psql -h {host} -U {user} -W
```

Create an empty database for the map.

```sh
CREATE DATABASE {database};
```

Connect to the database.

```sh
\connect {database};
```

Install the PostGIS extension into the database.

```sh
CREATE EXTENSION postgis;
```

Import the map into the database.

```sh
java -jar openlr-map-importer-{version}.jar \
    --input.junctions=/path/to/junctions.csv \
    --input.links=/path/to/links.csv \
    --importer.type=postgres \
    --importer.postgres.url="jdbc:postgresql://{host}/{database}?user={user}&password={password}"
```
