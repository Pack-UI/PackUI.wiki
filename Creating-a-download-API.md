# Introduction
PackUI allows developers to create their own API's for users to download. Below you'll find how to **Add your API to PackUI** and an **Example API response**

## Adding your API to PackUI
coming soon

## Validating your response
You can validate your response by checking your json against [this](https://raw.githubusercontent.com/thijnmens/PackUI/main/schemas/packUI.download.schema.json) schema

## Example response
```json
{
  "$schema": "https://raw.githubusercontent.com/thijnmens/PackUI/main/schemas/packUI.download.schema.json",
  "version": "1.2.4",
  "title": "Example pack",
  "description": "Example response of a PackUI download API",
  "author": "ThiJNmEnS#6669",
  "artist": "Various artists",
  "difficulty": 8,
  "color": "#A62587",
  "creationDate": "1656341297",
  "lastUpdate": "1684091748",
  "tags": ["Example", "Casual"],
  "cover": "https://cdn.discordapp.com/icons/1024941834373439509/ed7750aa1d562c5437ba83ffda484048.webp",
  "icon": "https://cdn.discordapp.com/icons/1024941834373439509/ed7750aa1d562c5437ba83ffda484048.webp",
  "songs": [
    {
      "title": "Song 1",
      "author": "Author 1",
      "artist": "Artist 1",
      "bpm": 215,
      "download": "https://cdn.discordapp.com/attachments/1007260711552036974/1075443974581526659/AWC_Final_L-X_LORELEI.zip",
      "seizureWarning": true,
      "difficulty": 10,
      "events": 6578,
      "tiles": 3400,
      "duration": 319,
      "cover": "https://i.ytimg.com/vi/G6WpxJLc2ss/original.jpg"
    },
    {
      "title": "Song 2",
      "author": "Author 2",
      "artist": "Artist 2",
      "bpm": 215,
      "download": "https://cdn.discordapp.com/attachments/1007260711552036974/1075443974581526659/AWC_Final_L-X_LORELEI.zip"
    }
  ]
}

```