# Creating new levels

## General

The levels are defined in StageFactory.kt. 

## Commented Example
            22 ->  // number of the level. Must be in increasing order.
            {
                // Define the size of the virtual grid where all elements (nodes) will be placed.
                // All chip coordinates will refer to this grid.
                // A standard size is 50x50. Bigger grids are allowed, they will require scrolling.
                initializeNetwork(70, 60)

                // Define the chips (nodes) and their positions on the virtual grid.
                // Each chip must have a unique ident.
                // The type may be ENTRY, CPU or empty for standard slots.
                // You should have at least one entry and at least one CPU.
                // Multiple entries and multiple CPUs are allowed.
                createChip(5, 10, ident = 101, type = Chip.ChipType.ENTRY)
                createChip(20, 10, 1)
                createChip(40, 20, 2)
                createChip(40, 50, ident = 999, type = Chip.ChipType.CPU)

                // Define the connections between the chips.
                // 'from' and 'to' refer to the chip idents defined above.
                // Each link must have its own unique ident.
                //
                // By default, connections have 4 'copper lanes'. The 'mask' parameter can be
                // used to hide one or more of them to avoid visual crossing of the lanes
                // in order to prettify the layout and make it more circuit-like.
                // It has no influence on gameplay.
                // The mask is applied by bitwise AND: 0x0f shows all lanes, 0x0e suppresses the
                // right-most, 0x07 the left-most, and so forth.
                createLink(101, 1, 1 )
                createLink(1, 2, 2 )
                createLink(2, 999, 3, 0x0c)

                // Define the track(s) that are used by the attackers.
                // A track is just a sequence of connections. The first link should start on
                // an ENTRY node, the last one should end on a CPU node.
                // You must ensure that the links  are connected to each other,
                // i.e. that the track is logically possible
                // in your grid layout. Otherwise, you will see attackers appearing out of nowhere.
                // It is not possible to include the same link twice in a track, although you
                // can pass through the same node more than once using different links.
                //
                // An arbitrary number of tracks can be defined, and they must have idents
                // 0, 1, 2, ... in continuous order. An attacker will chose one of the tracks with
                // equal probability. If you want a higher probability for one of the tracks, just
                // copy it multiple times.
                createTrack(listOf(1, 2, 3), 0)
                createTrack(listOf(1, 2, 3), 1)

                // Define the waves of attackers. The waves are executed subsequently in the order
                // given. Preferably they should increase in strength.
                //
                // There will be attackerCount attackers in the wave. They will have a random
                // strength ranging from 0 to attackerStrength. Higher attackerFrequency and
                // attackerSpeed will make the wave considerably more dagerous.
                // Optionally, a number of travelling coins can be defined that will come with the
                // wave; use this sparsely to avoid coin inflation (not more than 1 per level).
                //
                // Attackers are shown in binary as long as their number is not too big, otherwise
                // in hexadecimal. The alternative method createWaveHex only creates hex attackers,
                // even for small numbers.
                createWave(16, 3, .08f, 1.1f)
                createWaveHex(24, 80, .12f, 1.4f, coins = 1)

                // You can limit the types of chips that can be bought by the player.
                // If none is given, all chip types are allowed, even future ones.
                data.chipsAllowed = setOf(
                    Chip.ChipUpgrades.SUB, Chip.ChipUpgrades.POWERUP, Chip.ChipUpgrades.SELL,
                    Chip.ChipUpgrades.SHIFT, Chip.ChipUpgrades.MEM, Chip.ChipUpgrades.ACC
                )

                // Number of coins that are rewarded for the completion of a level. A good number is 3.
                rewardCoins = 3

                // Marker for the last level in the current implementation. Remove this when adding
                // more levels.
                // Keep in mind that you must change the value of Game.maxLevelAvailable, too.
                type = Type.FINAL
             }