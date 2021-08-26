Logos, branding, frames, treasure chests, etc., for each of the elements. Here is where you explore the elemental themes. You need these basic things for the website, for the promotional keys, and for the limited edition NFTs. You also need to create themed sleeves for each element and for each project/influencer.

Since you are digging into it anyway, you might as well see what you can come up with for a motion-rigged treasure chest for each of the CardanoKeys as requested on his Discord channel. A good sprint project.

"I need 6 designs (even a detailed drawing) for our loot crates 🔑 1 design for each material (Iron, Bronze, Silver, Gold, Diamond and Obsidian); and I want YOU to do that for the keymunity."

We'll go round and round on this, but the current color map for the elements is as follows:

Earth = Green
Fire = Red
Water = Blue
Air = White
Energy = Purple

Artifacts = Yellow

Each card will have a border, background, and color scheme consistent with its parent element and will vary from there based on the set.

Consider making the cards Hex-shaped. This will add an interesting element and tie to the sandbox mode.

Consider placing Elemental Keys into a transparent globe diorama for consistency of shape and the ability to emphasize the particular element in a small elemental scene rather than just a simple 3D key object.

This was done in Blender.
https://www.youtube.com/watch?v=XawAQTT-9SY

Consider hiring Never Engine (Trevor and Alyssa Scott) to do the graphics and promotional handing of the Rasayana CCG IP.

We will need a top level illustrator for the drawing, but since CryptoKeys already uses Blender, it makes sense to go with Blender and Unreal Engine. Realistically, how much of this can I do myself? The more I do myself before getting others involved the simpler the entire process will be. Install and begin to play with Blender and Unreal 4. Unreal 5 us coming out soon as well.

Coordinate with Bajuzki about art and development. Having the same arrangements as those that will be developed with Rektangular Studios should be an appropriate path to take. That is, each team is intact on its own, but they cross paths from time to time in a mutually beneficial manner.

It's time to have a serious conversation about the workflow. The debate up to this point has been between Unity and Unreal. Unity for the 2D/3D versatility, and Unreal for the gorgeous graphics and FX. What we've been missing in that entire discussion is the fact that we have a long way to go before even getting to building the game engine, and *all the graphics leading up to that engagement can be done in Inkscape and Blender. I think it's time to take a step back and plan out the logos and icons that will be needed for the initial presentation, and block out the steps of the pipeline that have to be in place to start cranking them out. Inkscape and Blender to start. Later, we can see just which way we need to jump to take it to the next level.

As for collaboration, we obviously need in-house artists, but it's just going to have to be founder at first. There's no problem having artists come and go for drawing the various cards as we go on, similarly to how Wizards does their cards. However, that doesn't work without an established design guideline, and we probably need to have a long conversation with a current/former artist who have illustrated cards for them in the past.

Also, consider focus of detail. You start building all of your assets in Unreal and people won't know where to look. With an illustration, there's a lot more flexibility to wash out details to draw the eye to the most important parts like face and hands.

Define and stick to your scope. Otherwise, you'll drift off into the storm and be lost at sea.

I think we need to start in Inkscape to do the logos, marks, icons, and basic card templates. Go as far as you can. Approach it as a professional and learn best practices out of the box. The costs you may(will) incur up front will pay dividends over time and will pay for themselves many times over as you get deeper into the project.

When it comes to 3D modelling and FX, do everything you can do in Blender before even cracking the menu on Unreal. Do the same thing about learning the professional workflow and doing it right with Blender. Rinse/Repeat.

This is a good reference for learning Inkscape/GIMP. https://www.youtube.com/c/LogosByNick
This is a good reference for learning Blender. https://www.youtube.com/user/AndrewPPrice

Is it worth it to just bite the bullet and subscribe to Adobe Creative Cloud? https://www.adobe.com/creativecloud.html
Annual plan, paid monthly -- US$52.99/mo
Annual plan, prepaid -- US$599.88/mo
Monthly plan, -- US$79.49/mo

As Andrew Price (Blender Guru) says, "The upfront cost is often the cheapest part of the equation."

--but, damn!

Although we haven't brought any sketches to light with regard to the logo for Rasayana, we have discovered another company within the crypto space with a logo that is shockingly close to our original idea.

https://www.georgiacompanyregistry.com/companies/rubicon-crypto-llc/

Another logo quite similar to what we have in mind is that of Morgan Creek Entertainment.

https://en.wikipedia.org/wiki/Morgan_Creek_Entertainment

Consider creating all logos, icons, and card templates borders as vector functions.
This leaves them to be adjustable by devs in the future without necessarily involving art devs.

https://en.wikipedia.org/wiki/Vector_graphics

Graphics[Point[
Table[Sqrt[n] {Cos[2 Pi n GoldenRatio],
Sin[2 Pi n GoldenRatio]}, {n, 1000}]]]

image

This puts another check in the pro column for investing in the Wolfram tool set, because we can generate these expressions and functions and alter and view them on the fly inside a Wolfram Notebook, and then copy and paste the code and results into GitHub.

Consider using Figma to prepare the mock-ups for development and presentation.

https://www.figma.com/

For a more detailed look at how a card might be generated, consider the following proposed layers:

Bottom base layer, dark gray in color with rounded corners. Defines the size and shape of the card.
2nd layer base element design earth, fire, water, air, energy.
3rd layer is the base object/image/illustration for that card (upper section).
4th layer is parchment background for text on card (lower section).
5th layer is the vector generated pattern of the frame based on the elements involved in the card (max two and blend left to right?).
6th layer is the text overlay describing the powers of the object/image/illustration. May include icons for powers that fit over the frame.
7th layer is the embossed icon for the element centered in the lower part of the text area (lower section).
8th layer is the reverse of the card. The card sleeves. Animated GIF with the Rasayana logo embedded. I'm thinking it will be a rich, dark brown texture, with the frame borders and logo in gold foil. The animation will show a glowing spark running along these details and swirling into the center of the logo.
If we store these layers as separate files in the IPFS system and assemble them upon minting, then the image will truly not exist before it gets minted/assembled into existence. We could even run a mathematical operation that imprints a unique watermark on the parchment section of the image derived from the hash of date/time/policy/etc., to prove each card is unique.

Perhaps the icon itself could be a mathematical hash modifying the element icon and embossed onto the parchment layer.
This could be thought of as the fingerprint of that unique card. Maybe it can even be holographic/prismatic.

NOTE: the icon must never block descriptive text, so there will have to be a region of the parchment that is off limits to the text layer.

One can't help but wonder if this isn't an overly complicated way of creating the assets, but it allows great freedom for the smart contract to change the look of the card over time by simply swapping out layers (object and text) and recompiling the image. I feel the extra work at the front end will reap greater benefits over the life of the NFT. This would also allow for future changes and updates as the technology matures without altering the underlying smart contract policy. It is simply done by updating the information in the script that the smart contract points to.

It may also help to provide greater resilience against fake copies.

To expand on the above with smart contracts logic there should be a way to not even place the holographic foil of the fingerprint unless it is a genuine and valid policy and minting. Therefore, even if people find the assembled image on IPFS, it won't ever have the foil seal because that gets programmatically added when the system recognizes it is valid.

@wdmason
wdmason
20 days ago
Maintainer
Author
It might make sense to engage dcSpark in some capacity to give feedback on whether this level of complexity is even feasible within the Plutus framework. Given the compressed hash that goes into the Blockchain (cbor expression), most of the complex logic should be able to be executed off-chain.