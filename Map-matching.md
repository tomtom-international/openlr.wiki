## Introduction

Some location reference types refer to locations on a map.
These are `LineLocationReference`, `PointAlongLineLocationReference`, `PointOfInterestWithAccessPointLocationReference`
and `ClosedLineLocationReference`.

A map matcher is used by the decoder to a sequence of paths through the location reference points of the location reference.
The map matcher is passed the location reference points and returns a sequence of paths to the decoder.

The decoder finally applies any offsets in the location reference to these paths.
A `LineLocationReferece` contains a positive and negative offset. The first path is trimmed by the positive offset,
the last by the negative offset. The paths are then concatenated to build the final path.
A `PointAlongLineLocationReference`, `PointOfInterestWithAccessPointLocationReference` contain a positive offset.
A point along the path at this offset is found.

The project comes with a default map matcher with a behaviour like that described in the
[OpenLR whitepaper](http://www.openlr.org/fileadmin/user_upload/openlr-whitepaper_v1.5.pdf).

## Default map matcher

When matching a sequence of location reference points onto the map, the default map matcher performs
the following steps:

- Find a set of candidate positions on the map for each location reference point.
- Score these candidates according to properties of the location reference point.
- Choose best candidates for each location reference point.
- Try to find a path between the best candidates at consecutive location reference points.

The behaviour of the map matcher can be tuned via configuration settings. Please see the `config.yaml`
file in the `openlr-map-matcher-impl` module for a list of all settings.

### Finding candidate positions

The map matcher searches in a circle around each location reference point for all lines intersecting
the circle. The radius of this circle in meters is configured through the `maxDistance` setting.
The location reference point is then projected onto each line in this circle to find the nearest point
on the line to the location reference point.

Location reference points are normally found on valid nodes, so it is good, in additional to the projection
point, to also consider valid nodes that lie within the circle.
The extremity of the line is also considered if it lies within the circle and is a valid node.
For all but the last location reference point, the start of the line is considered. For the last location
reference point, the end of the line is considered.

For each position, the bearing angle of the line at that position is calculated. The `bearingDistance`
setting configures the distance in meters away from the position along the line to calculate a reference position.
The angle from the position to this reference position is the bearing angle.

The difference between the bearing angle of the location reference point and the bearing angle of the position
is calculated. If the difference is too large, the position is excluded from consideration. We do not
want to consider lines that are heading in the wrong direction. The `maxBearingDifference` setting controls
the maximum allowed difference in degrees for a position to be considered.

### Scoring candidate positions

Each candidate position is then scored according to the properties of the location reference point.
The following components contribute to the overall score of the candidate position.

- the distance away from the location reference point.
- the difference in bearing angle to that of the location reference point.
- the difference in functional road class to that of the location reference point.
- the difference in form of way to that of the location reference point.
- if the position is on a valid node.

#### Distance score

The distance score is calculated using the following formula `(maxDistance - distance) / maxDistance`.
The candidate position gets a score of 1 if it has the same coordinates
as the location reference point and gets a progressively lower score the further it is away.

#### Bearing angle score

The bearing angle score is calculated using the following formula `(maxBearingDifference - bearingDifference) / maxBearingDifference`.
The candidate position gets a score of 1 if it has the same bearing angle as the location reference point
and gets a progressively lower score the further it is away.

#### Functional road class score

The `functionalRoadClassScores` setting is a table that is used to determine the score a candidate
position receives for its functional road class. The table is a lookup of the functional road class of the location
reference point to the functional road class of the candidate position to a score between 0 and 1.

#### Form of way score

The `formOfWayScores` setting is a table that is used to determine the score a candidate
position receives for its form of way. The table is a lookup of the form of way of the location
reference point to the form of way of the candidate position to a score between 0 and 1.

#### Valid node score

Valid nodes are real world junctions. Location reference points tend to be placed on valid nodes since
these points tend to match well across maps. If the candidate position is a valid node it gets a score of 1.
Otherwise it gets a score of 0.

#### Weighting score components

The  above score components are weighted to produce an overall score between 0 and 1.
The `distanceWeight`, `bearingWeight`, `functionalRoadClassWeight`, `formOfWayWeight` and `validNodeWeight`
configuration settings control these relative weights. These weight settings should sum to 1. Adjusting these
weights allows you to tune the score contribution of the individual components. For example, if functional
road class is unreliable, you might reduce `functionalRoadClassWeight` and increase instead `distanceWeight`.

### Choosing best candidates

The candidates are ordered according to their score.
In order to speed up the runtime of map matching, only the best scoring candidates at each location reference point
are considered.
The `minScore` setting configures a minimum score a candidate must have to be considered.
The `maxCandidates` setting configures the number of candidates to consider for each location reference point.

## Find path between best candidates

The map matcher attempts to find the shortest path between the best candidates at consecutive location
reference points. The path attributes of the location reference point constrain the search. The path
should be no longer than the maximum allowed distance and should not traverse any lines with a functional road class
of lower importance than the specified functional road class.

Due to potential differences in maps, it is necessary to allow some tolerance in these constraints when trying
to find a path. The `absoluteDistanceTolerance` setting configures a distance in meters that is added
to the maximum allowed distance. The `relativeDistanceTolerance` configures an added distance as a fraction of the
allowed distance. When using both settings it is important to note that the `absoluteDistanceTolerance` is applied
before the `relativeDistanceTolerance`.

The `lowestFunctionalRoadClassTolerance` configures a tolerance for the lowest allowed functional road class
along the path. The setting is a table that maps the lowest functional road class value in the location reference
point to a potentially lower functional road class.
