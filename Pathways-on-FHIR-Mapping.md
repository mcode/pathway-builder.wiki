# Pathways to CPG Mapping

This is an evolving wiki page for mapping the internal data model for pathways into CPG. This page builds off [Pathways on FHIR]() and [Pathways on FHIR Resources]()


## Overview
Each pathway in the builder will map to a `RecommendationDefinition`. Although the builder supports joining branches again, the CPG exporter will not. Anywhere two branches of the pathway rejoin the CPG representation will have the entire sub-tree copied. Each `ActionNode` will map to only one `ActivityDefinition` but the `RecommendationDefinition.action` may have duplicate entries for the same `ActionNode`. In general the `Recommendation.action`s will be all of the `ActionNodes` as well as any `BranchNode`s whose parent is also a `BranchNode`.

## Mapping

### Pathway to `RecommendationDefinition`
Mapping the pathway metadata to a Recommendation is very straight forward.
![Screen Shot 2020-08-06 at 2 45 22 PM](https://user-images.githubusercontent.com/53485517/92508478-b4647800-f1d6-11ea-9004-54d665dcd487.png)

### 