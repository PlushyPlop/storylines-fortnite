# storylines-fortnite

Media for the Fortnite storyline on the Storylines hub: https://plushyplop.github.io/storylines/#/fortnite

This repo holds only the heavy files (the films as HLS). The hub repo (PlushyPlop/storylines) holds the menu, the written story, the graph data and the player, and its `storylines/fortnite/manifest.json` points at the files here by full URL:

```
video/full/index.m3u8    the full film (2h 9m), 720p HLS; chapters and seasons are stretches of it
video/recap/index.m3u8   the story in 15 minutes
```

Served by GitHub Pages at https://plushyplop.github.io/storylines-fortnite/ . Keep it under 1 GB and every file under 100 MB.
