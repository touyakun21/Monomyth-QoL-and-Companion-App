# Monomyth-QoL-and-Companion-App
An independent, WIP effort to add some quality of life features to Monomyth as well as a Companion App suitable as a full player's guide, while also supporting a full blind playthrough. Customize the companion to facilitate the exact playthrough you'd like to have!

I wanted to share my progress on a couple things and gauge community interest regarding me sharing it with you all. I wanted to say upfront that this is a couple months of work on two things: a companion app, with distinct PC and mobile versions, that is specifically catered to Pokemon Monomyth (though I hope to adapt to other pokemon games, if there’s interest), and a number of quality of life patches to Monomyth itself. All programming is entirely AI, and given the stance on this kind of work many share, I wanted to say this first and expressly state that if the community has no interest in this, or if Monomyth’s creators don’t want this kind of content to exist, I’ll respect that and not publicly share anything. This was all done expressly for personal use from the outset. I did my best to make the companion app into something I’ve always wanted in a pokemon helper app but was never able to find, 

Options Menu Additions:

 <img width="476" height="318" alt="settings - txt speed" src="https://github.com/user-attachments/assets/c430c12a-b72d-4d59-8272-4253b395f3c3" />
 
1.     Text speed - Slow (base game speed), Fast, Instant
A.      slow is 1 character per frame, fast is 2, and instant shows everything at once. some content, like in-game battle text, does not wait for an A press before moving to the next dialog, so 'instant' may make things harder to read, but if you pair this with no attack or pokemon animation, it can feel closer to a speedup without sacrificing music or other usability with game systems.

<img width="480" height="331" alt="settings - rtc" src="https://github.com/user-attachments/assets/04a3c2df-a020-4432-a588-92257df36861" />

2.     L Button – RTC button mapping
A.      With this On, Hold L and hit select to move the real time clock forward one day, effective immediately. For interactables in the wild (apricorn trees, apricore balls), take one step and it will respawn. For NPC related daily events (the trading house in wormsborough), if you use it while inside that area, simply exit into a new area and come back. Hold L and hit Start to revert the time to your system’s clock (which also counts as moving the clock and will have the same effect). For those that don’t mind resetting the relevant system clock to reload daily events, this saves you the extra work outside the game and keeps everything in the game itself.

 <img width="483" height="316" alt="settings - run, rename, join, pickup, hold item" src="https://github.com/user-attachments/assets/c90a287d-90df-4620-a2f6-5bfd7a1bcb73" />

3.   -  Walk/Run – choose to swap these so run is the default, and hold B to walk.
 
4.   -  Renaming – Choose to have the game ask you to rename a pokemon once caught, or skip the question entirely.
 
5.   - Join party – Choose to have the game ask if you want to replace a pokemon in your party with the one you just caught. If selected, the replaced pokemon will be sent to your pc in the same manor as the caught pokemon.
 
6.   -  Pickup/Honey – Choose to have all items obtained via pickup or Honey Gather go straight into your bag. This can happen even if the relevant pokemon has a hold item, and end of battle game-text will notify you of what item was picked up.
 
7.   -  Hold Item Refill – Choose to have consumable hold items be automatically replaced after battle, if one exists in your bag. End of battle text will note this occurred each time, and still happens if that pokemon is knocked out. Do note this only happens upon battle “completion” i.e defeating a trainer, or defeating or catching a wild pokemon. If you lose or run away, this will not occur.

 <img width="481" height="323" alt="settings - wild hold item, item finder, hatching, dexnav" src="https://github.com/user-attachments/assets/057adae0-24fa-457c-ad38-cebbd37af4fc" />

8.   -  Wild Pokemon Hold Items – Choose to have wild pokemon be guaranteed to drop their hold item upon defeat, removing the need to consistently lead with pokemon that have access to thief, covet, etc. or catching pokemon and checking after the fact.
 
9.   -  Item Find – Choose to use the game’s default Item Finder, or the Dowsing Machine, used in other base games and hacks. The Dowsing Machine is a one-time use key item that permanently places a white dot at the top left of your screen. When you are near a hidden item, arrows will appear inside it and guide you to the right direction, changing color as you get closer. When standing on the right spot and facing the right direction, it will change to a full dot, and pressing A will collect the item. You may only need to re-activate it when closing and reloading your game.
 
10.  Egg Hatching – Choose to have all eggs hatch in 1 cycle (~255 steps). When checked, this applies only to eggs generated after the setting was changed. Existing eggs will match the setting that was active when they were generated.
 
11.  DexNav – Choose whether to use the DexNav as seen in Pokemon Unbound, with a few caveats.

<img width="730" height="481" alt="dexnav screen 1" src="https://github.com/user-attachments/assets/555be675-b1fb-4df2-a6f9-6f6539125863" />

About the Dexnav, and changes from Unbound:

A.      Chain levels have been incorporated into Search Levels directly. As search levels are permanent, you no longer have to worry about unwittingly dropping chains from a random cutscene or other wild encounter, or building a chain just to have to throw it away due to real life circumstances forcing you to close the game. However, Chains in Unbound provided shiny roll bonuses at exact chain levels. To rectify this, starting from search level 50, you now get +5 shiny rolls every 10th search level, and from search level 100, you get +10 shiny rolls every 10th level. At the max search level of 255, you get +10 shiny rolls every encounter.

B.      To search for a pokemon using DexNav, you must first have seen or caught the pokemon. Once seen or caught, you can select it in dexnav and ‘scan’, or register it to the R button, which will scan for that pokemon each time you press it. If successful, a land or water wild spot in that zone will shake, and if you reach it, an encounter with that pokemon is guaranteed. If it fails, a message will say so, and you must take 1 step before you can use it again. “Seen” pokemon have a successful scan rate equal to twice their spawn rate in that zone, while “caught” Pokemon have a much higher success rate that is further modified by search level, eventually becoming guaranteed scans.

<img width="967" height="643" alt="dexnav 4" src="https://github.com/user-attachments/assets/97453f0c-5a9e-4e83-8cec-5cf42d14308a" />

C.      By search level 5, a successful scan will show a black bar at the bottom with various information: Whether it has a hold item, 3 stars denoting how many perfect IVs that pokemon has (Gold star = 1 perfect IV, with grey stars denoting you can get up to 3 perfect IVs in this way), the pokemon’s ability and egg move (if it has one), an eye with an arrow showing which direction the pokemon can be found, and its search level on the right.
                  i.          Changes from Unbound:
1.   -   The hold item graphic is now not the generic hold item graphic from the party menu, but the actual item that pokemon is currently carrying. So for pokemon with 2 potential hold items, you will know which it has before starting the encounter.
2.   -   In Unbound, search level and a random luck chance could drastically boost the level of a newly caught pokemon. Given the length and breadth of Monomyth, and how much clear work was put into a consistent leveling curve and catching up weaker pokemon, this function has been removed entirely.
D.      For better transparency into DexNav’s mechanics, two new screens have been added to the DexNav, with the dexnav open in an area with wild pokemon, press start while hovering over the pokemon of your choice to see a new screen that shows the exact percentages for the above elements to occur relative to that pokemon’s Search Level.

<img width="748" height="484" alt="dexnav screen 2" src="https://github.com/user-attachments/assets/abc26248-5c17-4863-8fac-9c4991e269fe" />

<img width="718" height="481" alt="dexnav screen 3" src="https://github.com/user-attachments/assets/d888339c-5b8e-4b1d-9cd9-492134786758" />


   i.  This first screen will show your pokemon’s search level, and the current odds for it to have an egg move, perfect IVs and how many of them, shiny rolls, and the chance for it to have a hidden ability. The background display changes depending on if that pokemon is found on land or water, and the zone you are in. All egg moves a pokemon can learn have an equal chance of appearing via DexNav scan.
1.      Changes from unbound:

A.      The mechanics related to friend codes unlocking hidden abilities in Monomyth have been preserved. Without a registered friend code for a specific pokemon, you will not be able to find their hidden ability in this manner. Once it is registered, the odds increase according to search level and are equal to Unbound.
   
   ii.          You can press start again on the first screen to see a multi-page breakdown outlining all percentages according to search level, and other facets regarding search mechanics.
   
   iii.          Super Luck and Compound Eyes retain their ability to increase hold item odds via DexNav. If your lead pokemon has either of these abilities, it greatly increases the odds of a wild pokemon having a hold item. You can find exact information on page 3 of the second systems screen in DexNav.

E.       As mentioned, Search Levels per pokemon are permanent to your file, and carry over to New Game+. Due to how this and other new information is stored in the rom, Search Levels will persist even if you start a brand new game. If you wish for a completely fresh save, you must remove the save file entirely and let the rom load a new one, or if on real hardware, delete the entire save file at the intro screen by holding Up and Select, then pressing B.

F.       NOTE: while using the DexNav is a playstyle choice that makes pokemon collection more efficient, learning egg moves in this way allows you to learn your pokemon’s egg moves potentially much sooner than the game originally intended. Whether you see this as a fun feature, or a method that cheapens the game’s difficulty, just be aware before choosing to use it.

Other QoL Changes:

12.  Your Brother now hands you the DexNav along with the Pokedex in the beginning of the game. If it is On in the settings, it will permanently rest in the select shortcut screen (as Monomyth maximized space limitations for items, a new key item could not be created). Search levels will still build even if it is turned off, and search levels remain on your save no matter how long you turn DexNav off, as the setting simply removes it from the select menu, not it’s functionality.

 <img width="1099" height="657" alt="brother tutorial" src="https://github.com/user-attachments/assets/a081e646-76ca-4608-bf00-c2d1ce5460ea" />

13.  The brother now offers tutorials for the pokedex, dexnav, and move learning. Asking “How’s it goin?” defaults to his base game dialog. Choosing dexnav will have him explain the basics, and while move learning wont need to anything new, he will clearly inform you about the limitations concerning tutor moves and egg moves. This includes that tutor moves are only taught once, and that both tutor moves and egg moves are *permanently* removed if you replace them (mostly…see further below).

<img width="734" height="475" alt="egg move delete warning" src="https://github.com/user-attachments/assets/8456701a-33a2-4528-af2b-ca54687854d3" />

A.      QoL 13-A: If you are learning a new move and select a move to replace that is either an Egg move or Tutor move, a new popup will display and let you know that is the case, and ask for your confirmation. Monomyth does not keep egg moves or tutor moves in a pokemon’s memory, so once deleted you cannot learn it again in any way, and if a tutor move is deleted, the tutor will not teach this move again.

 <img width="725" height="497" alt="move item party" src="https://github.com/user-attachments/assets/db5bf95c-0944-443c-8e7c-8cfe1a762f3c" />

14.  You can now move items between party pokemon. Select a pokemon and choose item, and you will now see Give, Take, and Move, allowing you to move or switch items between them without going in and out of the bag.

 <img width="721" height="478" alt="party menu pokedex" src="https://github.com/user-attachments/assets/dd82efbf-373b-4ffb-95b8-ab81054f4308" />

15.  You can now access a specific pokemon’s Pokedex entry via the party menu. Select any pokemon and choose “Pokedex” to be sent directly to that pokemon’s pokedex page. Aside from minor QoL, this has a bigger function in regards to the following point.

 <img width="772" height="560" alt="pokedex move relearn 1" src="https://github.com/user-attachments/assets/a1dbad11-affb-417a-9d89-7709524d5c47" />
<img width="743" height="494" alt="pokedex move relearn 2" src="https://github.com/user-attachments/assets/78b76fa8-d49d-486f-a53c-4ce5caea0a60" />
<img width="755" height="551" alt="pokedex move relearn 3" src="https://github.com/user-attachments/assets/3aa4482a-2d9e-4921-b787-33efdeed237a" />
<img width="774" height="560" alt="pokedex move relearn 4" src="https://github.com/user-attachments/assets/b8162514-a23a-482c-b590-19815daf6dcf" />

16.  Once you obtain the upgraded pokedex late into the postgame story, you can relearn or learn any of a pokemon’s available Egg moves, tutor moves, level up moves, and any learnable TMs or Hms that you own, straight from their pokedex page. All available moves will be highlighted red, and you can press A on any move to bring up their moveset and choose a replacement, all within the pokedex screen itself. The text will appear in the grey bar below the move list. This will only make available the TMs and Hms you own, moves already learned by level up, and egg moves that pokemon line has already learned, explained below.

A.      With this feature unlocked, Egg Moves and Tutor Moves are now learned across an entire pokemon family. If you breed or catch a Leonte via dexnav that knows parting shot, or teach one the Tutor Move South Wind, all future Leonte and Anolith can learn those moves from their pokedex page. To access it, however, you must select ‘pokedex’ from their menu in the party screen. If you select pokedex on the main menu and pick any pokemon, their move list will not be interactable, as with the vanilla game. This is so the game knows where the move to be learned is going (both pokemon species and level), and prevent pokemon from learning moves they normally couldn’t. This also allows you to train new pokemon in the same family in the future without losing a limited tutor move, or time you put into teaching an egg move (if you find a shiny or a new pokemon color you prefer).

   i.          As with search levels, egg and tutor memory is permanent once you save. They carry over into new game+, and future new games if you did not delete the save file. As the upgraded pokedex also carries over into new game+, this should greatly streamline a 2nd play.
   ii.          Egg and Tutor moves are registered in the upgraded pokedex from the beginning of the game, even before you obtain it, so every pokemon you’ve found or hatched an egg move or taught a tutor move will that move registered to its species line permanently, even if you replace the move or release the pokemon later.

 <img width="712" height="479" alt="old bay island fly shortcut" src="https://github.com/user-attachments/assets/90a07527-312f-4dfb-9dbf-e8c32f640346" />

17.  The traveler’s camp points in Old Bay, once found, can now be reached via Fly. After unlocking the first one, the fly map will have an identical traveler head icon over the Old Bay region. Select it to be sent to the traveler’s map, where you can then select a camp and be teleported to it. This saves about ~1 minute, as you would originally need to fly to new old bay city, then run to the south exit and past one wild grass patch to reach the traveler, where you could speak to and travel from there. Note this does not circumvent unlocking the camp points, as you can only fly to ones you’ve visited.

<img width="721" height="478" alt="mission log 1" src="https://github.com/user-attachments/assets/75ca7b0d-2c8e-4bb4-a7cf-4fe0fd7971cd" />
<img width="712" height="480" alt="mission log 2" src="https://github.com/user-attachments/assets/3f55b889-eabd-4704-b113-bc51e59e2efc" />
<img width="723" height="480" alt="mission log 3" src="https://github.com/user-attachments/assets/bbd646ad-dc7d-4aee-a065-c86689ba25a6" />
<img width="716" height="481" alt="mission log 4" src="https://github.com/user-attachments/assets/f6f03cb3-7658-474b-a1a8-b3f12dc90a84" />

18. The mission log has been added to the game, adapted from Pokemon Unbound. This is still a work in progress as I QA that the flags to denote when quests start, finish, or fail are loading correctly and continue to bug test. As the party menus in Monomyth are highly customized and I wanted to avoid jankifying it, the mission log now rests in the pokenav and has replaced the displayed exit button. You can now only exit the pokenav with the B button, though as this is common for most other menus I hoped this would stay intuitive enough. The major addition here is the “Overworld Events” tab. As the game has a more fluid structure in terms of the organic way “side quests” occur and complete, all optional interactions (favors via npc, interacting with objects, etc) have been divided between “Missions” and “Overworld Events.” Missions are the more traditional sidequests where an issue is identified to resolve, then you resolve it, then go back to the side quest source where a reward is given. As with Unbound, the quest will update in the mission log 
 
Companion App
The companion app is a comprehensive companion to track progress, rate your teams, and all the way up to a full player’s guide. While it aims to contain all information you could want to know about Monomyth, You can also opt for a customizable Spoiler Free mode. With all settings checked, this companion becomes a barebones reference as you begin your adventure, allowing you to track pokemon you’ve caught and create and manage main and side quests yourself, without spoiling what’s to come. Unchecking options within spoiler free will allow some greater functionality: Use an interactive world map that only shows regions you’ve unlocked, or allow it show all npc and item locations, or keep it blank and make your own custom pins and comments. Every section, be it items, Tms, the pokedex page, etc. can be customized to reveal newly available items as soon as you unlock an area (by typing in the area name in the unlock page), or keep everything blank as you find things yourself. All picture references will be with spoiler free settings on so nothing will be spoiled as you peruse and see what is here, and only pokemon from the first couple routes of the game will be shown. Also note that all areas that can display future content – pokedex, move tabs, tutors, team builder, etc. – will be fully restricted 

<img width="1916" height="676" alt="pokedex 1" src="https://github.com/user-attachments/assets/465800e4-784f-4849-9bcc-51c1bb3adc3c" />
<img width="1894" height="959" alt="pokedex 3 filters" src="https://github.com/user-attachments/assets/7afbc30e-f615-4d59-a698-c70f953ff41f" />
<img width="1903" height="837" alt="pokedex 4 show evolutions" src="https://github.com/user-attachments/assets/f8afa367-f01a-4fa4-85ea-879a36b5309d" />
<img width="1903" height="538" alt="pokedex 6 pokedex progress" src="https://github.com/user-attachments/assets/1c243033-6097-4c71-addf-534ae8c895c9" />
<img width="1880" height="789" alt="pokedex 7 pokemon to catch" src="https://github.com/user-attachments/assets/8ced7005-4644-4130-9605-40146a5bb43c" />
<img width="1875" height="896" alt="pokedex 5 egg moves 1" src="https://github.com/user-attachments/assets/373656e3-576b-4224-ad81-803416184da4" />
<img width="1896" height="958" alt="pokedex 5 egg moves 2" src="https://github.com/user-attachments/assets/112e44fd-b9bc-46f4-af2d-65ca77b1f4a6" />

1.	Main pokedex
a.	The main pokedex page not only houses the pokedex proper, but a number of filters that allow you to search for pokemon in your existing pokedex in a number of ways, as well as show succinct lists for any new egg moves or tutor moves you’ve unlocked. Spoiler free settings allow you to decide to display anywhere from the entirety of the games egg and tutor moves, or to only show what’s available based on the pokemon you have registered as caught.

<img width="1921" height="838" alt="pokedex 1 1 main filters, column adjust" src="https://github.com/user-attachments/assets/c63fc0d9-56e9-4b05-b60d-e3b8884b4919" />

b.	The main pokedex hosts a number of columns to show you all potential information you may want to know for a pokemon. Every column is adjustable, or can be hidden completely from the above preset. Due to existing spoiler settings, there are no hidden abilities displayed and the “Where to find” only shows the areas that you have already unlocked. You will also see a number of themes throughout the screenshots, which can all be toggled via the ‘theme’ button at the top right, and these can be set per-page or for all pages, with your customized theme settings able to be saved as well.

<img width="1892" height="862" alt="individual pokedex page 1" src="https://github.com/user-attachments/assets/8debf84d-f3cb-4689-af1d-2eb8444c0123" />

c.	Individual pokemon pages display all perfunctory information for that pokemon. The screenshot also shows you are able to enter any friend codes you collect for a specific pokemon line. Once entered, it is saved for that pokemon line and will display on the pokedex page. If you do not wish to fully engage with finding friend codes from others, you can adjust spoiler free settings to input pre-filled friendcodes for every pokemon line in the game. Type matchup damage displays account for Monomtyh’s unique 2.5x damage taken on a double weakness.

<img width="1907" height="975" alt="individual pokedex page 2" src="https://github.com/user-attachments/assets/8130f564-6468-423a-ba46-8bed088557e9" />

d.	Pokedex move lists include any priority adjustments and specific effects  are clearly written in -X, +X format.

<img width="1896" height="957" alt="individual pokedex page 3" src="https://github.com/user-attachments/assets/5611e3d2-9933-46a0-8dd8-689e7147d070" />

e.	Egg moves display all possible egg moves a pokemon can learn, though it also shows the exact pokemon you can learn those moves from, and how those pokemon can learn it, so you no longer need to constantly bounce back and forth between pokedex pages to find exact egg group matches, and then search those matches’ pokedex pages to see if that pokemon has the move you want to learn. If the move requires chain breeding, this will be denoted with arrows between the relevant parents from left to right. In the screenshot above, you can see that for Marmroot to learn natural gift, you would level a male sweeshell to 25, breed with a female cottonee to get a male cottonee, then breed that with a female marmroot to get the move. There is also tabs in the companion for those new to Breeding, IVs, and EVs, or would like a refresher.

<img width="884" height="788" alt="spoiler unlocks" src="https://github.com/user-attachments/assets/46abe7a1-f2db-4b2f-a0cf-8bd325dd24da" />
<img width="876" height="708" alt="spoiler free settings" src="https://github.com/user-attachments/assets/e1b9b51e-1ff8-4de2-bb78-f4a77784c51e" />

2.	Spoiler Unlocks
a.	Spoiler Unlocks is how you will manage how content is dolled out to you via the companion app. Typing in a new area name will “unlock it”, meaning the pokemon and items that are available in that location will potentially display. As there is no true direct link between the dex and the game, this will always at least display the land-based pokemon that can be caught in the wild in that new area. If you enter a later area name, but either didn’t or forgot to enter story-based area names inbetween that and your last entry, the dex will unlock them automatically for you. 
b.	With the above settings checked, however, this is the only new information that will display. Showing newly discoverable TMs or Tutor moves will only occur after you find and register them on the item tracker tab, and pokemon catchable only via fishing rod, surf, rock smash, etc. will also only display after you have registered that you own those items. This will also dynamically update the move and egg lists of pokemon in your pokedex, so that you will only ever see information in these areas relevant to what you can actually do in your game in the moment.

<img width="1910" height="918" alt="moves 1" src="https://github.com/user-attachments/assets/8dea4ccb-d38a-4306-a477-b2aee8303e74" />

3.	The moves, abilities, TMs, Tutors, Items, and Vendors tabs all show their relevant information based on the areas and items/tutors you have unlocked. 

<img width="2496" height="1235" alt="team builder 1" src="https://github.com/user-attachments/assets/6da75222-bdf8-4a31-adee-212c1d2da7d9" />
<img width="2521" height="1360" alt="team builder 2" src="https://github.com/user-attachments/assets/5cd28852-3d6c-4a22-bc73-4b3b606347ac" />
<img width="1729" height="1141" alt="team builder 3" src="https://github.com/user-attachments/assets/d2e413ac-8c03-47f8-8c20-1b5d32209a37" />

4.	Team Builder:
a.	The team builder is where you can register your current team and up to 6 more pokemon, both for record keeping and evaluation. Shorthand move descriptions keep information concise and organized, and you can also record pokemon levels, so that any move suggestions given to you in evaluations will be relevant to your exact team and what they can learn. This is not meant for anything competitive, but a casual space where you can get a quick reference to enemy types you are strong or weak against, what areas you could improve, identifying some basic archetypes you may be lacking in (physical/special sweepers, walls, etc.) and what you can realistically do with your existing pokemon team to cover up those holes, before resorting to building new pokemon entirely.

<img width="1934" height="956" alt="SF quest page 1" src="https://github.com/user-attachments/assets/8112ee7f-ec6e-44d2-bf76-a163491c2a06" />

5.	Main and Side Quests
a.	The main and side quest pages come with two separate functions. When checked in spoiler free, they are open journals with which you can write up any notes and in any way you like. If you find something relevant you want to note on the world map (and you’ve marked it as available to use), you can click to pin the exact spot on the world map, and its coordinates will be saved next to that quest step for you to reference later. You can also freely search among all the different categories within the journal, so you can write specific keywords if you like, for example, and be able to reference and display just the exact information where those keywords were entered.
b.	 If you want the full guide displayed while in spoiler free mode, however, quests will display for you step by step, and you must check a given quest step before the next one displays, allowing you to keep your spot and review what you’ve done before. 

<img width="949" height="661" alt="world map 2" src="https://github.com/user-attachments/assets/e4ed3986-9941-40a4-8de3-8bbd248c99ce" />

6.	World Map
a.	Finally, the world map houses the entirety of every npc, item, hidden item, and map tile in the game. You can choose to have this all readily available, hide the world map entirely, or have a completely blank world map that unlocks empty map tiles only as you unlock the area. You can then add your own custom map pins and comments to track your progress in the way that you want. the circled pin above links to the comment made in the main quest image above that!

