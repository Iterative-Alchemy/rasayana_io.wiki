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

**Algorithmically Generated Music**
Haskell has algorithmically generated music http://www.euterpea.com/download-and-installation/
Algorithmically generated music creating ambient based on the decks, and then specifically based on the cards and effects that have been played. Possibly the same for sound effects. Need sound designer that works with Euterpea.

**Format code with Prettier**
Suggest using a Visual Studio Code extension(s) like Prettier to format the code for each of the languages used, including Markdown for industry standard consistency and readability.

**Marketplace**
one-click app. marketplace. think about these things from the beginning. let your mockups be the forcing function for community building before trying to sell the first set.

The marketplace needs to have several functions built in. Buy booster packs, gems, sleeves, skins, avatars, etc. Auction cards you don't need. Trade for cards you want. Show your library, or at least cards you want to sell in an interactive gallery where the potential buyer can pick on the card to interact and make an offer. Sell from the gallery if the offer is agreed on. Say if the hidden reserve is met by the offer at the end of the auction.

The gems could be tokens and they could be used internally for all transactions, but minting tokens on a side chain and buy/selling to ADA can get complicated in ways you may not want to deal with. They could, for example, be used to arbitrage the changing price of ADA. There could end up being some regulatory impact to using them. Need to research further into this function.

Also, look into Xsolla for onboarding cash. This adds another element. Buying gems for cash and then buying ADA with the gems. Life is complicated.

Port over some comments now living in the core section and continue the discussion here. Xsolla has all the earmarks of a complete solution to the revenue generation mechanic that we need. They have even partnered with Bitpay and thus have the ability to handle Bitcoin transactions. Not ADA. Not yet. Inevitable? Yes.

This still doesn't address the issues around selling gems or trading items between players. However, the player inventory system appears to have the foundation for this feature when integrated with Cardano smart contracts. Also, it appears the inventory system tracking all the cards a player would have in their inventory appears also to be handled within tools Xsolla offers. How well could it be to integrate remains to be seen, however.

When you are ready to discuss whether ADA will be supported in their marketplace application suite, email integration@xsolla.com to begin that conversation.

You can't give Xsolla 5% of the auctions and trades between players. At most, you would be taking 1% for processing those in a safe and secure manner. This suggests building out the framework of the marketplace system with another application and plugging in Xsolla only where it is applicable to buy gems and spend them on booster packs. Fungible Tokens (booster pack cards) cosmetic card skins, sleeves, etc. would be candidates for being handled with Xsolla, but if you rarely pop an NFT in there as well, you are asking for trouble trying to integrate those things since you need a wallet address to accept the NFT.

There would also have to be a way to pass a token for an NFT if you are going to use it in the same forging system that produces copies of other cards.

There's a big problem with having thousands of cards in your library if you are going to be storing that information on the blockchain. If on a side chain, who takes care of the absolute security of that information? Customer inventory and virtual currency balance cannot ever be put at risk. It must retain the utmost security with very frequent backups. (Such as every time there is a change in the account?)

Game modes and revenue generation. In addition to selling packs, there has to be a way to generate revenue in an ongoing basis. Entry fees for tiers and game modes might be one way to do this.
Win or lose, you gain experience? Maybe just gain it when you win? Gain more when you win? Experience would just be a way to measure how much you've played. The leaderboard would be more about how many games you've won.

If you divide by seasons, you can charge an entry fee for each season that brings in fresh $ADA into the system. You then offer unlocks for something that is really hard to earn, but could be reached faster if you bought some of that unit (such as crystals, gems, prismatic gems, etc.).

You would also be able to unlock these items by winning (harder, but you eventually get there). Reference the MTG: Arena store.
The key is that you can buy or earn gems, but you can only ever spend them. You can't extract them from your inventory and use them elsewhere (this saves some very complicated issues).

The gold and gems you earn remain captured in the system (I'm not sure how, but I'm fairly certain this avoids certain regulatory issues with handling market tradeable tokens of value) and are used for the microtransactions within. (yes, including vanity items and skins).

There is a serious financial matter that has to be considered with regard to the functionality of the marketplace. What problems do we bear in creating an environment where people can buy gems in cash and sell them into ADA? Where do we get the ADA to fill those trades? What regulatory issues are we tripping over when the application goes parabolic? Taxes? If we use XSolla, what would we be setting ourselves up for? Would we ever consider selling gems back into cash?

When it comes to creating incentives for people to keep playing and keep spending into the system, certainly rewarding success in the different elements is a natural way to accomplish this. The addition of being able to make money reselling cards and NFTs has to also be a part of the story.

Consider a subscription option that would ensure consistent and continued support. This would open the door for giving out keys for that subscription as well. One month, three months. Some interval of time to get used to the benefits of the subscription vs Free play options. All of this can tie into the Xsolla platform offering as well.

One way to solve the problem of winning or buying or trading into NFTs might be to preload your Receive address, but they change whenever they get used.

Until there are safe APIs that can interface with wallets, I don't think there's a solution other than copy/paste receive address. Probably, you should use Buffy Bot, or at least the application, even if it gets reskinned for the game. You'll have to talk to Marco and Adam Dean about that.

**Sound**
Sound effects and music would possibly be provided by jakelefkowitz
Might have to look for someone else. He's under contract with Blizzard and not legally allowed to work on another similar game platform without permission (which he won't get for something like this). Will revisit this later as he won't be working there forever.
Begin with stock sound FX and other assets in the Unreal Engine.
Sound Designer is the title of the specific person we are looking for to acquire and iterate on these sound assets.

**Leaderboards**
Deck-based leaderboards. This would allow others to analyze the success of decks and cards, which would encourage buying more booster packs to get a chance to pick up certain cards that have been proven in the leaderboards to be successful.

**NFT-Maker Pro***
This tool suite is set to become an effective solution for multiple support systems needs and bears further investigation. It is specifically being designed with whitelabel solutions in mind. (minting, marketplace, royalties, etc.)