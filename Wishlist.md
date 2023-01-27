## Wishlist of Features

- Visible patch notes
  - View patch notes of previous versions
- "Canary" branch to allow granular updates
  - This will require some research into the best way to handle the ROM data for these kinds of updates
- Completely 100% optional sounds and music for the launcher to set the mood
- Cleaner interface with less room for user error
- User GitHub token to help prevent rate limiting
- Ability to roll back to a previous patch version
- Add Steam Deck-specific checks to behave closer to a native application
- Put social media links in the launcher (discord, twitter, etc)
- Remove the separate branches for the time being
  - "Stable" is an approximation at best
- Ability to choose from different "options" the player can choose to customize their experience
  - Red water, HQ models, etc.
  - Will require reading four bytes from BLOCKS.TAB at 0x000A4A1C, then adding 000A4AA0 to it
  - There's the possibility of a simpler solution, as well...
- Look into MudBlazor for potential front-end upgrade