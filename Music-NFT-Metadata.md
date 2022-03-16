# STRUCTURAL CONSIDERATIONS FOR A MUSIC NFT STANDARD

## Core Purposes

Let's say (an assumption) music metadata has the following 3 core purposes. 

* Presentation
* Discovery
* Identification

So far the current proposal seems to have a primary focus of **Presentation**. However, it is highly likely that demand will soon come for **Discovery** and **Identification**. 

Also, in recent years, the single track format has become a significant packaging approach for music releases, due to streaming (spotify, apple music, soundcloud, etc). Music NFTs have followed using this approach and it certainly has benefits. However, physical releases and a large number of artists still choose to release using multiple track formats. There is a hybrid scenario too, where it is possible to either by a single track in a release or all tracks in one go. The current proposal currently makes multiple track NFT releases pretty awkward to handle but it isn't clear that it should do.

While we don't have the time or energy to elaborate these use cases yet, it would be a desirable property of the standard if evolution / extension to support these was straightforward.

## Current Constraints

### Limited Artist Information

The current proposal supports very limited information about the artist. Essentially only the name as a single standalone property. What will happen when metadata producers and consumers wish to include further artist info, to support Discovery (e.g. artist country) and Identification (e.g. artist id for machine processing)? 

While the example below will work, it seems clumsy and will likely become messy. In code, for artist based components, it will be necessary to pass on the whole metadata object rather than just artist properties. 

```js
metadata.artist = "Ly Trang"
metadata.artistId = "xxx-xxxx-xxxx-xxxx"
metadata.artistCountry = "vn"
```

What if we made the artist property an object just with a single property currently? The following is likely to be cleaner.

```js
metadata.artist = {
  artist.name = "Ly Trang"
  artist.id = "xxx-xxxx-xxxx-xxxx"
  artist.country = "vn"
}
```

#### Change Impact

##### Get Property

```js
metadata.artist
```

becomes

```js
metadata.artist.name
```

##### Set Property

```js
metadata.artist = "Ly Trang"
```

becomes

```js
metadata.artist.name = "Ly Trang"
```


### Only A Single Track

The current proposal places the asset/media properties at the top-level and then contains release/packaging info under a "project" object. Unfortunately, this makes Music NFTs with more than a single track difficult to consider/implement. 

If we 'flipped' the structure, so that the current project info was at the top and the track/song info was embedded in an array, then the standard could support EPs and Albums today without change in the future. 

If marketplaces wished to continue focusing on single track releases, then they can fix their track count at 1 with a single track at element 0 of the track array. 

If the Music NFT community also wished to only support a single track as an initial standard, then a 'schema profile' concept could be introduced. This would have a name such as "Song NFT" metadata profile and would require the track count to be fixed at 1 with a single track at element 0 of the track array.

#### Proposal Impact

##### Get Property

```js
metadata.duration
```

becomes

```js
const song = metadata.track[0]
song.duration
```

##### Set Property

```js
metadata.duration = newDuration
```

becomes

```js
const song = metadata.track[0]
song.duration = newDuration
```

### SCHEMAS

#### AMENDED SCHEMA

```js
{
  "version": string, // schema version
  "title": string,
  "artist": {
    "name": string
  },
  "artwork": { // project artwork may be different from track artwork
    "uri": string,
    "mimeType": string,
    "nft": { // nullable
      "chainId": string,
      "contractAddress": string,
      "tokenId": number,
      "externalUrl": string,
    }
  },
  "genre": string, // nullable - added
  "tags": [string], // nullable - added
  "notes": string, // nullable
  "numTracks": number,
  "type": string, // eg: ep, album, compilation
  "originalReleaseDate": DateTime ISO8601, // (or sumn) - nullable
  "recordLabel": string, // nullable
  "publisher": string, // nullable
  "compilation": boolean, // this boolean matches ID3 tags but is redundant (very open to removing)
  "links": [string], // nullable - undecided on this one
  "tracks": [ {
    "title": string,
    "artist": {
      "name": string
    },
    "description": string, // nullable
    "duration": number, // seconds
    "mimeType": string,
    "trackNumber": int, // nullable - starts at 1
    "artwork": {
        "uri": string,
        "mimeType": string,
        "nft": {...} // nullable
    },
    "visualizer": { // nullable
        "uri": string,
        "mimeType": string,
        "nft": {...} // nullable
    },
    "genre": string, // nullable
    "tags": [string], // nullable
    "lyrics": string, // nullable - could be their own NFT
    "bpm": number, // nullable
    "key": string, // nullable - open key notation (e.g. 6a)
    "language": string, // nullable
    "license": string,
    "isrc": string, // nullable
    "locationCreated": string, // nullable
    "recordedAt": string, // nullable
    "originalReleaseDate": DateTime ISO8601, // nullable - open to a different standard
    "recordLabel": string, // nullable
    "explicit": boolean, // nullable
    "credits": [ // nullable
      {
        "name": string, // e.g. Daddy Kev
        "collaboratorType": string, // e.g. composer, songwriter, performer, producer, mixingEngineer, masteringEngineer
      }
    ],
    "links": [string], // nullable
    "lossyAudio": string, // nullable - possibly redundant w/ animation_url
    "isInstrumental": boolean,
    // proposed by Foundation 👇
    "thumbnail": string,        
    },
  } ],
  // OpenSea standards 👇
  "image": string,
  "name": string,
  "external_url": string,
  "animation_url": string, // if this is lossless audio, should we include a mimeType?
  "attributes": {
    "artist" : string,
    "project": string, // nullable
    "??bpm" : number, // nullable
    "??key": string, // nullable
    "genre": string, // nullable
    "recordLabel": string, // nullable
  }
//  "losslessAudio": "<uri>", // redundant w/ contentURI & potentially animation_url
//  "samples": [],
//  "software": [],
//  "instruments": [],
//   "isRemix": false,
//  "originalSong": "", // for remixes
//  "additionalMedia": [], // how does this compete w/ visualizer?
//  "livePerformance": {
//     venue, date, etc
//  }
}
```

#### CURRENT SCHEMA

```js
{
  "version": string, // schema version
  "title": string,
  "artist": string,
  "description": string, // nullable
  "duration": number, // seconds
  "mimeType": string,
  "trackNumber": int, // nullable - starts at 1
  "project": { // nullable
      "title": string,
      "artwork": { // project artwork may be different from single artwork
         "uri": string,
         "mimeType": string,
         "nft": { // nullable
             "chainId": string,
            "contractAddress": string,
            "tokenId": number,
             "externalUrl": string,
         }
      },
      "notes": string, // nullable
      "numTracks": number,
      "type": string, // eg: ep, album, compilation
      "originalReleaseDate": DateTime ISO8601, // (or sumn) - nullable
      "recordLabel": string, // nullable
      "publisher": string, // nullable
      "compilation": boolean // this boolean matches ID3 tags but is redundant (very open to removing)
      "links": [string] // nullable - undecided on this one
  },
  "artwork": {
      "uri": string,
      "mimeType": string,
      "nft": {...} // nullable
  },
  "visualizer": { // nullable
      "uri": string,
      "mimeType": string,
      "nft": {...} // nullable
  },
  "genre": string, // nullable
  "tags": [string], // nullable
  "lyrics": string, // nullable - could be their own NFT
  "bpm": number, // nullable
  "key": string, // nullable - open key notation (e.g. 6a)
  "language": string, // nullable
  "license": string,
  "isrc": string, // nullable
  "locationCreated": string, // nullable
  "recordedAt": string, // nullable
  "originalReleaseDate": DateTime ISO8601, // nullable - open to a different standard
  "recordLabel": string, // nullable
  "explicit": boolean, // nullable
  "credits": [ // nullable
      {
        "name": string, // e.g. Daddy Kev
        "collaboratorType": string, // e.g. composer, songwriter, performer, producer, mixingEngineer, masteringEngineer
      }
  ],
  "links": [string], // nullable
  "lossyAudio": string, // nullable - possibly redundant w/ animation_url
  "isInstrumental": boolean,
  // proposed by Foundation 👇
  "thumbnail": string,
  // OpenSea standards 👇
  "image": string,
  "name": string,
  "external_url": string,
  "animation_url": string, // if this is lossless audio, should we include a mimeType?
  "attributes": {
   "artist" : string,
   "project": string, // nullable
   "bpm" : number, // nullable
   "key": string, // nullable
   "genre": string, // nullable
   "recordLabel": string, // nullable
  }
//  "losslessAudio": "<uri>", // redundant w/ contentURI & potentially animation_url
//  "samples": [],
//  "software": [],
//  "instruments": [],
//   "isRemix": false,
//  "originalSong": "", // for remixes
//  "additionalMedia": [], // how does this compete w/ visualizer?
//  "livePerformance": {
//     venue, date, etc
//  }
}
```

## Challenges of Supporting Multiple Tracks

Just wanted to add some discussion of challenges related to extending the proposal to support multiple tracks as suggested. 

As mentioned under 'Core Purpose' there is a hybrid scenario where individual tracks on a multiple track release can be purchased. How could this be handled in a Music NFTs world?

* Option 1 - Offer Single Track NFT Releases Only
* Option 2 - Offer Single Track NFT Releases with a non NFT Multiple Track Bundle Option (which bundles the single track NFTs)
* Option 3 - Offer Single Track NFT Releases + a Multiple Tracks NFT Release Option 

With the existing proposal, single track NFTs work well for all options. The track as media is purchased and the metadata mostly describes the track, with some context provided by the "project" object. 

With the updated proposal, the single track as part of a set of multiple tracks context is harder to model and starts to feel awkward? Essentially, the 'release' info is provided and then the single track included. There's potential here for the metadata to look like it is missing the other tracks (that weren't purchased). An attribute (or attributes) would need to be included to indicate that this wasn't a full purchase. Feels ugly. 

Another difficulty with multiple track packaging is, should the owner be able to sell individual tracks subsequently? If so, then the single track single NFT model works quite well again. As the track is already separate from the other tracks and can be traded independently. With the multiple tracks proposal then it won't be possible to sell individual tracks (without very weird 'splitting the bundle' functionality). As a note, artists may, or may not, wish to allow un-bundling or reselling of individual tracks from multiple track releases.

Finally, existing smart contracts may also have constraints when handling multiple track releases. For example, Zora includes two fields for token info. One for the media itself and one for the metadata. Current expectations are that the media field is linked to a single media resource and the metadata field to a single metadata description. How would this support multiple tracks? It could be weird. There could be a zip file or similar packaging (which is how DSPs usually deliver) but this wouldn't align to well with current marketplaces, music apps, etc which would be expecting a playable media file.

A challenge with the single track model is how are multiple track packages handled, if only treated as a bundle of separate NFTs? One approach would be to include a release (or project) identifier in the "project" object. This would allow single tracks to be gathered into a single package subsequently (if potentially a little painfully).
