## Favorites

### Favorites.txt File location

```
ITGMania/Save/LocalProfiles/<ProfileID>/Favorites.txt
```

The file is created automatically the **first** time you favorite a song.

### How to favorite a song?
There are three ways to favorite a song:
1. **Spin pad code** on **ScreenSelectMusic** while hovering over the song.\
   *Pattern:* `R D L U R` **or** `L D R U L` (clockwise / counter‑clockwise)
2. **Spin pad code** on the **Evaluation Screen** right after playing a song.
3. **Sort Menu → Add to Favorites** (menu option).

After favoriting a song with the pad codes, you'll receive a message and hear a sound to indicate the song has been added/removed from your favorites.


## 4. Playlists – shareable, drop‑in packs

### 4.1 Where to put them?
If you want to add a playlist that is only visible when a specific profile is active, you'll want to drop it into the Playlist folder within that Profile. If you want the playlist to be visible for everyone, regardless of profile, drop it into the Playlist folder within the theme's ``Other`` directory. In both cases, the Playlists folder does not exist initially and will need to be created manually.
```
# Profile‑scoped (only shows when this profile is loaded)
ITGMania/Save/LocalProfiles/<ProfileID>/Playlists/<AnyName>.txt

# Machine‑wide (visible to every player)
Themes/Simply Love/Other/Playlists/<AnyName>.txt   # example path – varies by theme
```

*Create the **`Playlists`** folder yourself if it doesn’t exist.*









## Favorites vs. Playlists

Both Favorites and Playlists utilize Preferred Sort functionality, but their purposes and behaviors differ:

| Feature       | Purpose                                             | Location                                                    | Editable In-Game?                |
| ------------- | --------------------------------------------------- | ----------------------------------------------------------- | -------------------------------- |
| **Favorites** | Likely Frequently updated, personalized list of songs      | `Save/LocalProfiles/<ID>/Favorites.txt`                     | Yes                              |
| **Playlists** | Static*, shareable sets of songs (e.g., tournaments) | `Save/LocalProfiles/<ID>/Playlists/*.txt` (or theme folder) | No (currently manual edits only) |

- Favorites are automatically sorting alphabetically as new songs are added (even if the file is edited manually)
- Playlists remain sorted as they are written in the file explicitly

- Both Favorites and Playlists have support for additional sections; however, adding additional sections to your Favorites at this time will cause all future additions and removals to only act on the bottommost section (It will attempt to add/remove the song from the bottom section ignoring the rest making the entire file no longer editable in-game.
 

