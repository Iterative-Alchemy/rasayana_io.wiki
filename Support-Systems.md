**Suite of support systems**

Story Mode
Arena Mode
Sandbox Mode
Personal Deck
Stats/Dashboard
Leaderboard
Marketplace
Store
Auction
Gallery
Training matches vs AI
Stake Pool
Governance
Donations


wdmason
on Jul 22
Maintainer
Author
In particular, there are at least two problems to solve here. 1. Processing ownership transfer of cards, and 2. Processing the initial minting of cards. Since we are going to be running a Cardano stake pool, that's one way for people to participate, but it also makes sense to support the algorithmic stable coin that will also be a part of the ecosystem. What doesn't make sense is creating our own token from scratch.

@wdmason
wdmason
on Jul 22
Maintainer
Author
Ideally, we'd like to combine running a stable coin with doing the work off chain that needs to be done and being able to generate enough revenue to share that revenue with the community that is helping to secure that chain. We're not trying to make that be three separate operations, though, with no direct way to fund the off-chain work that needs to be done. We also don't want to be running some sort of private token that has no velocity in the outside market. A lot of careful thought by some pretty smart people needs to go into solving this particular problem.

@wdmason
wdmason
on Jul 23
Maintainer
Author
We should also add that storing ownership of each card code forever in multiple locations is also a really important feature that needs to be built in.

The game itself should be broken down into two modes. Story mode and Arena mode. Story mode would be built first and would allow small puzzles and quizzes to unlock cards, while the Arena mode would take quite a bit longer to develope as it should be a AAA quality Arena card game out of the box and needs a great deal of backend development as well as a tremendous library of graphical assets before it can reach that stage.

Thus we could say that each milestone would consist of three phases, and milestone one would be the MVP, milestone two would be the story mode, milestone three would be the arena mode, and the support modules would fit into these larger milestones. This would greatly help in defining the scope along the way. Using Git/GitHub terminology and structure would help as well. Maybe we don't even need ZenHub and it would get in our way later on as we grow. Y keeping everything 100% open source from the beginning.

@wdmason
wdmason
on Jul 21
Maintainer
Author
An early version of story mode could even be modeled after the explainer videos that you get paid crypto for in Coinbase.

Consideration must be given to the topic of security and hackers trying to build fake cards. Since the mechanics will be the same across the board, the server-side can whitelist fixed functions that are known-good. If the client tries to alter those fixed functions, it simply won't pass the check against the approved hash (beware the technical cost of this system). With regard to the cards themselves, it would obviously not make sense to track what would eventually become hundreds of thousands of cards on the Cardano mainnet.

A centralized database would seem to be a good solution, but that would have the obvious vulnerability of a centralized attack surface.
Better yet, why not run a blockchain based on all of the best of the Cardano technology (ADA or Djed stablecoin) that simply carries two extra pieces of information: xxxxxxxxxxx (SHA 256? hash for the unique card) belongs to addr1xxxxxxxxxxxxx (current owner address).

From the author of the CCG Toolkit for Unreal.
AaronScott — Today at 3:45 AM
Hey @román, The toolkit is built on Unreals default networking model and generally runs gameplay logic on the server, so everything should be server authoritative to reduce the risk of players cheating. You can also add other things like Epics new anti-cheat features to also assist with this. This level of security is definitely something that is much larger than the toolkit itself but it shouldnt step in the way of adding this level of security for your game.

https://discord.com/channels/594720427411243029/777496368310779904/867688840298496011

Given the demands of the different modules of the Rasayana support systems, consider doing a deep dive into the Wolfram Alpha Engine.

https://www.wolfram.com/engine/

There is a subscription cost involved in utilizing this tool, but it may be the universal application we've been looking for. Further research and sandboxing is called for.

Per the PlayerMint Town hall 01AUG2021, consider integrating NFT-MAKER pro and PlayerMint toolkits rather than creating these tools from scratch in-house.

https://playermint.com/
https://www.nft-maker.io/

Also, don't forget about the ground already broken with the Buffy Bot team.

With regard to the option of using PlayerMint PMX, as a consumer of the PMX token for the Rasayana ecosystem, it would be wise to consider ways that it can be created or mine internally. While this may not be possible or practical directly, perhaps an option to run a PMX node may help solve issues of securing the PMX blockchain or side chain while at the same time acting as a source faucet for PMX in the Rasayana marketplace? Further discussion is warranted.

**Deck stat tools**

analysis tools built into the initial toolset that players will later be able to use to analyze their decks and leaderboards with success of matches. This will help motivate people to buy more cards to get the ones they want.

**Future project - Music Videos**
Future project - smart contracts and embedded animations for music videos.
Given this example, note the animation embedded into this video. https://www.youtube.com/watch?v=1LH5JcJtV94

Now, consider unlocking this extra animation with a smart contract that proves ownership. Everybody could copy and play the music like they do now. In the end, you want as many people to hear it as possible, but only those who have paid for it unlock the extra capabilities such as embedded animations that really make it pop.