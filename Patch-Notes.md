## Version 2.5.2 (2024-Jun-5)
- Fixed "Your 7TV Emotes" and "Use Another Channel Emotes/7TV" fail on fetching emotes

## Version 2.5.1 (2024-Jun-2)
- Added Global Twitch Emotes (Hard) category
- Included a lot more words to Global Twitch Emotes
- Fixed Images for BTTZ/FFZ/7TV (Hard)
- Small Bug Fixes
- Added two slightly different hooray cheers that play at random

## Version 2.5.0 (2024-Jun-1)
> Working on a bigger Project. But
People are still interested. So I update.

- Fixed images for certain categories. Especially 7TV. (One day ill actually store the images myself. sorry)
- Added a new Filter region "Famous People" and moved valid categories to it.
- Added Historical Figures category
- Small changes to website looks
- Fixed a small build issue. (I hate NPM)

Adjusted Categories
> Mostly added and removed some words
- Valorant (New agents, new words)
- 7TV 
- Live Streamers. (Made it more relevant)
- Youtubers (Only added one more youtuber)
- Superheroes (Added more superheroes)
- TV Shows


## Version 2.4.0 (2022-Oct-30)
- Added scoring system
- Added top 5 list
- Added scoreboard panel to side panel

> For a correct guess, both the streamer and viewer receives a score
>
> Viewer scores are calculated by how fast and frequent they win a round
>
> Streamer score are calculated by the total scores of the top 15 and the total rounds they have won

- Word guesses no longer allows trailing characters
- Added more sounds effects to round game play
- Updated 7TV Emotes
- Minor style adjustments
- Adjusted default settings
- Fixed not being able to skip a round during round starting
- Updated "How to Play"


## Version 2.3.3 (2022-Oct-21)
- Added Round Start Delay (You can turn it off in settings)
- Small Adjustments to wording and styles


## Version 2.3.2 (2022-June-19)

- Added option to prevent a chatter to guess their own word in Chat Words
- Chat Words now remembers it options when you reopen the panel

## Version 2.3.1 (2022-June-18)

- Added Disney Movies
- Added Companies/Brands
- Added Minecraft
- Added Jobs
- Small styles changes



## Version 2.3.0 (2022-June-04)

> Ever since 1.0 i was never happy with the colors. This update will try to fix this issue!

- New Color Design
- Minor Tuning to layout
- Minor Adjustments to Win and Lost animation
- Added animated background during gameplay

## Version 2.2.2 (2022-June-03)

- Fixed Channel Emotes failing to fetch emotes for certain users

## Version 2.2.1 (2022-May-28)

- Added Chat's Words Panel (Now your chat can add their own words!)
- Added a small animation to player's messages
- Added a link to another game
- Expanded "non-strict word check"

## Version 2.2.0 (2022-May-26)

- Couple Adjustments to visuals
- Expanded "non-strict word check". Now includes accents and more non-letters characters 
- Custom Words now has a UI (no more weird markdown!)
- Moved "Use Another Channel's Emotes" to its own panel category
- Fixed bug in Firefox where if the popup was blocked it would crash the entire site
- Fixed "Use Another Channel's Emotes" erroring when fetching certain valid channels
- Other Minor Bug fixes
* Added Secondary Languages Support

> Big thanks to [excellentgeek](https://linktr.ee/excellentgeek) for the french localization and the idea for adding them as an alt word


> When active, may show 0 or more vaild words in that language. The orginal english word will always be listed.  
>
> Secondary Language can be set in settings or set automatically if your browser is set to any of the supported languages.
>
> Said word, may contain a localization which will be shown as the primary word (This is what viewers will see). Or  a "Translated" variant which will be shown in the "Also Valid" list in the word window
>
> Words that contain a translated variant may have been created using translation software. In this update, it was made using DeepL
>
> Suppored Secondary Languages:
>
> - French (Localized)
> - Spanish (Localized/Translated)
> - German (Translated)






**Back-End Adjustments**
- Retro-fit category parser (from a different project *wink* *wink*)
- Refactor Panel Categories
- Added translate category tool using deepl
- Added category ui editor


## Version 2.1.2 (2022-Mar-03)
- Fixed icon oversize flash during page load
- Lowered pitch and compressed peaks for streak sounds
- Slightly lowered win sound volume
- Safe guard potential timer bug for users who saved their settings in earlier versions

## Version 2.1.1 (2022-Feb-08)
* Fixed visual bugs caused by google translate
* Added partial google translate support (all words are still in English)

## Version 2.1.0 (2022-Feb-04)

* Added "Use Another Channel's Emotes" (you can now use other twitch channel's emotes)
* Added Twitch Channel Name Sign in
* Added Objects category (biggest category yet)
* Minor bug fixes / Adjustments

# Version 2.0.0 (2022-Feb-01)

*Website Rewritten in React!*

_The old 1.0 had problems that i wanted to fix for a long time._ _Was also my first website ever._

_Since people are still interested in this site, i decided to give this site the real love it deserved._
_Not only it adds new features, but also the proper backbone to create even more cool things!_


- **Renamed Site to "Da Stream Charades". Mostly because I don't want twitch to come after me**

New URL: [https://dastreamcharades.net/](https://dastreamcharades.net/)

The old URL will redirect to the new one

**New Features/Adjustments**
- New UI
- OAuth support
- Better image error detection
- Alternative words, added to words that need it
- Non-Strict Word Check 
- Pause button, also a setting to pause on each round
- Brought back sub emotes!
- Clear All Button
- Volume Slider
- Streak sounds effects
- Word Window now displays the Category the word is from
- Search bar for categories


**Dev Tools**

- Tool to create new categories
- Tests to check for word check errors
- Telemetry, to help further improve the site


**Categories Changes**

- Updated Outdated Images to all Categories
- Reworked and Renamed Actions to Actions and Verbs
- Reworked and Renamed YouTube Channels to Youtubers
- Reordered and Updated BTTV/FFZ(Easy) and BTTV/FFZ(Medium) Emotes
- Updated Video Games
- Updated Live Streamers
- Updated Global Twitch Emotes
- Added alt words to couple of existing words
- Added Your 7TV Emotes
- Added 7TV Emotes
- Added BTTV/FFZ/7TV (Hard)
- Added Dance Moves
- Added Anime Shows
- Added Hunter X Hunter
- Added Fullmetal Alcemist

## Version 1.6.5 (2021-Nov-26)
* Unicode characters support for custom words and categories. Thanks @BotStop

## Version 1.6.4 (2021-Sept-07)
* Better contrasting colours
* increased next button volume
* Temporarily removed Sub Emotes. Due to twitch removing the old endpoint i was using. 😢 

## Version 1.6.1 (2021-Jan-25)
* Added Valorant, Overwatch, and League Of Legends
* Changed Next Button Sound

## Version 1.6.0 (2020-Nov-28)
* Added Channel Emotes. Thanks @karl-police
* Small Style Changes
* Checking for right word is more accurate
                    
## Version 1.5.1 (2020-Mar-21)
* Added custom words feature. You can now add in your own words now!
* Bug fixes

## Version 1.5 (2020-Mar-12)
* Website CSS and HTML rewritten
* New Look!
* Mobile Friendly

## Version 1.4 (Mar, 03, 2020)

* Added Animals
* Added Classic Memes
* Added Emojis
* Added already seen word indicator in word popout. This will save even when you close your browser, but if you clear your browser cache it will forget your seen words.

## Version 1.3.1 (Feb, 28, 2020)

* Reworked next word randomizer system.You will not get repeats so early, until you saw everything in your category selections.

## Version 1.3 (Feb, 25, 2020)

* Added Pokémon
* Added Video Game Characters
* Added Superheroes

## Version 1.2 (Feb, 23 , 2020)

* Redid T.V Shows
* Added Youtube Channels
* Added BTTV / FFZ Emotes (Med)
* Adjusted Games, Actions
* 17 More Words to BTTV / FFZ (Easy)

## Version 1.1 (Feb, 20, 2020)

* Added live Streamers
* Redid Movies
* Redid Actors, and Renamed to Actors / Singers
* Small Bug Fixes
