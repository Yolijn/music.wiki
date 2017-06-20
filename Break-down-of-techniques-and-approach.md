## Overview
### Background services
- Indexing of folders
  - **Input**: Root folders of music files
  - **Output**: Database with metadata of all music files inside the root folders.
    - Metadata in the music file (mp3, mp4, flac)
    - Album cover - image files in the same folder as the music file, matching album cover rules
- Add extra info to database based on available libraries and services
  - Lyrics
  - Metadata:
    - Genre - title and description
    - Subgenre - title and description
    - Similar artists
    - Similar tracks
    - Critic review of album - rating and description
    - Artist picture(s)
    - Artist bio

### Interface
...

## Indexing - Step by step
- [ ] Create a FIFO queue for finding and filtering contents of folders - we will call it the FindMusicFiles queue
- [ ] Create a FIFO queue for finding and saving metadata in mediafiles - we will call it the SaveMetadata queue
- [ ] Create a LIFO Stack for all found image files - we will call it the ImageStack
- [ ] Add all indexable root directories to the FindMusicFiles queue based on (absolute?) local paths
- [ ] For each folder in the FindMusicFiles queue 
  - [ ] Request content/children
    - [ ] For each folder, push it to the FindMusicFiles queue
    - [ ] For each music (mp3, mp4, flac) file, push it to the SaveMetadata queue
    - [ ] For each image file (jpg, jpeg, png, gif) file, push it to the ImageStack.
- [ ] For each file in the SaveMetadata queue
...

## Indexing - Techniques, libraries etc.
### FIFO queue
- NPM concurrent-queue
[https://www.npmjs.com/package/concurrent-queue](https://www.npmjs.com/package/concurrent-queue)
- NPM p-queue. I don't think we'd need an async FIFO queue per se, but It can't hurt to look at this anyway.
[https://www.npmjs.com/package/p-queue](https://www.npmjs.com/package/p-queue)

Both libraries seem to have [concurrency control](https://en.wikipedia.org/wiki/Concurrency_control), here's a link to the wikipedia page on it. 
- A less used, but possibly smaller and faser library NPM Train
[https://www.npmjs.com/package/train](https://www.npmjs.com/package/train)

### LIFO STack
I suppose the order in which the images files are added or looped through afterwards doesn't matter. I assume LIFO (last in first out) is easier to implement and use, if my assumtion is false we could probably use a queue or even a plain array to store these files.

### Request contents of folder In NodeJS
We can either use the normal [fs.readdir](https://nodejs.org/api/fs.html#fs_fs_readdir_path_options_callback) included in NodeJS or use a library like [graceful-fs](https://www.npmjs.com/package/graceful-fs), which queues readdir calls and retries them when a too many file decriptor error occurs.

### Metadata of music files
I think the npm musicmetadata library should do the trick, if not other libraries are out there. Musicmetadata is a somewhat regularly used one, and trying this one first will hopefully give more insight in nescassary features.
[https://www.npmjs.com/package/musicmetadata](https://www.npmjs.com/package/musicmetadata)

**Update**: musicmetadata seems to work for basic metadata retrieval. I just need to wrap it in a promise to return the whole metadata json for a track in one go.

I'm also thinking of using [https://www.npmjs.com/package/acoustid](https://www.npmjs.com/package/acoustid) based on the realy extensive [https://musicbrainz.org](https://musicbrainz.org) database of music metadata.
For example by installing the local dependency with ````brew install chromaprint````. **Note**: it takes a while!

And you need application fingerprint. To create an application, login to [http://acoustid.org](http://acoustid.org) and go to [https://acoustid.org/my-applications](https://acoustid.org/my-applications). 
Note: This is not the same thing as [https://acoustid.org/api-key](https://acoustid.org/api-key). You don't need to create a user-key for retrieving data.

Artist and album info:
[https://www.npmjs.com/package/music-md](https://www.npmjs.com/package/music-md)

Indexing - Github repo with prototype
[https://github.com/Yolijn/music/tree/Indexing/FindMusicFiles](https://github.com/Yolijn/music/tree/Indexing/FindMusicFiles)