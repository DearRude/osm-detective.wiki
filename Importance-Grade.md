OSM Detectives gives importance grade to each changeset. The higher their importance grade is, there is a higher chance that the changeset is suspicious. Importance grade is dependent on 21 factors that OSM Detective calculates directly and 13 factors that iD generates. It is considered that any changeset having an importance grade of more than 3 is suspicious and someone has to check it.

**Note:** Do not conflate `change` with `modify`. A change can be create, modify or delete.

## Factors
#### New user
- Any user with less number of changesets than 10
  - grade: 2
- Any user account created fewer days than 3
  - grade: 0.5

#### Disputed user
- Any user received more than 1 blocks
  - grade: 1
  - incremental grade: 0.5

#### Big Area
- Changesets with their area (in degree) is more than maximum
  - maximum: 10
  - grade: 2

#### Editor
- Changesets whose editor is not specified
  - grade: 3
- Changesets whose editors is not considered common (specified in [conf file](/dearrude/osm-detective/wiki/Configuration))
  - grade: 3

#### Comment
- Changesets with no comment
  - grade: 1.5
- Changesets whose comment contains suspicious words (specified in [conf file](/dearrude/osm-detective/wiki/Configuration))
  - grade: 3

#### Soruce
- Changesets with no source
  - grade: 0.75
- Changesets whose source contains suspicious words (specified in [conf file](/dearrude/osm-detective/wiki/Configuration))
  - grade: 3

#### Review
- Changesets with a review request
  - grade: 3

#### Mass Deletion
- Changesets that more than 80 percent of their changes are deletion **and** has deleted at least 40 entities
  - grade: 3
- Changesets with more than 150 deletion
  - grade: 4
  - incremental grade: deletion/150
- Changesets with more than 15 deletion of entities with tag.
  - grade: 4
  - incremental grade: deletion/150

#### Mass Modification
- Changesets with more than 150 modification
  - grade: 4
  - incremental grade: modification/150

#### Mass Creation
- Changesets with more than 200 creation
  - grade: 3
  - incremental grade: creation/200

- Changesets with more 50 building creation
  - grade: 1

#### Specified Importance
- Changesets containing a change in important ids (specified in [conf file](/dearrude/osm-detective/wiki/Configuration))
  - grade: 5
- Changesets containing a change in important names (specified in [conf file](/dearrude/osm-detective/wiki/Configuration))
  - grade: 5
- Changesets containing a change in important tags (specified in [conf file](/dearrude/osm-detective/wiki/Configuration))
  - grade: 5

#### Versioned entities
- Changesets in which the user changed an entity whose version is more than 20
  - grade: 2


## iD Warnings
Apart from factors that are calculated by OSM Detective, changesets that are uploaded with iD contain some validation tags. The grade of all is `(1 * n)` where n is the number of validation tags. 
- Almost Junction
- Very close points
- Crossing ways
- Disconnected ways
- Impossible oneway
- Incompatible source
- Mismatched geometry
- Missing roles in relations
- Missing tags in entities
- Outdated tags
- Private data
- Generic names
- Unsquare corners