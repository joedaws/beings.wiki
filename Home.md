# Simulating hierarchy, economy, and ELDRICH HORROR!
The ghouls, paranormals, and inter-dimensional beings of this simulation all require ichor to continue being beings. They must expend some 
ichor every day to remain in existence. The ichor can be obtained by beings either by visiting a spooky location (think of an abandoned library!) where it occurs naturally or from other beings. When visiting a location, the limited amount of ichor is absorbed into beings according to their rank, i.e., higher rank beings get to consume the maximum allowed ichor for their rank before lower rank beings are allowed to. Beings might have friends that they don't want to stop being, so they may provide some of their excess ichor to a friend. Beings might also take from other beings to obtain ichor. The ability to take ichor from another being depends on their ranks. Higher-ranked beings are much more likely to be successful at stealing ichor from lower-ranked ones. But it's not impossible for a low-ranked being to take from a higher-ranked one. 

Beings leave existence when they have no ichor to sustain themselves. Beings come into existence spontaneously at the lowest rank with a slight variation on starting ichor. Rank is determined by the current amount of ichor that the being possesses. If the current ichor of a being falls with the bounds of the associated ichor interval for a certain rank, then that being is that rank. For example, a being with 803 ichor has rank 2 or "Minister of the Deep".

## Ranks 
| Rank  | Name | ichor absorption | ichor buckets |
| ----- | -----| ---------------- | ---------------- |
| 1 (highest) | Old One | 100     | [1000, infinity) |
| 2           | Minister of the Deep | 50 | [800, 999] |
| 3           | Attendant of the Dead | 25 | [500, 799] |
| 4           | Doom Acolyte | 10 | [100, 499] |
| 5 (lowest)  | Ghast | 5 | [0, 99] |

## Nodes
The supply of ichor that each node can generate is a random value in the interval `[5*occupancy_limit, 50*occupancy_limit)`
so that if the node is completely full of beings and they are all bottom rank, there will be enough ichor
for each to make a full absorption. Beings can increase 

TODO 

Nodes have neighbors to which they are connected. Need to add this to the node struct and module.

Add something to change the occupancy and ichor supply over time if beings work together.
Similar to how cities grow and the overall supply of goods also increases.

ichor is now given out to whoever shows up first?

Whatever being arrives at a node first, they become first in the queue to extract ichor. When two or beings arrive, tie breaks are determined by checking seniority and then randomly if they all have the same seniority. 

### Ichor supply

Each node has a supply of ichor which is given out to the beings who occupy the node.

## Social interaction and connections

TODO

## What's the point of all this?
The goal of this simulation is to see if billions of beings can exist with cooperation 

It's clear from the setup that a successful strategy for a being is to be quite selfish. Taking all the ichor that they can so that they rank up and eventually never have to worry about obtaining ichor. 

> I'd like to know if there is a social structure which leads to a society of beings that don't always behave selfishly and resist adhering to the strict hierarchy inherent in the system.


