### [Bluesky](https://docs.rsshub.app/routes/popular#bluesky-bsky) (handle) 
- art
  - http://192.168.0.25:1200/bsky/profile/HANDLE_HERE/filter=posts_with_media
- other
  - http://192.168.0.25:1200/bsky/profile/HANDLE_HERE/filter=posts_and_author_threads

### [Docker Hub](https://docs.rsshub.app/routes/popular#docker-hub) (new image) 
http://192.168.0.25:1200/dockerhub/build/diygod/rsshub/latest

### ❌ [Fediverse](https://docs.rsshub.app/routes/popular#fediverse) (account) 

### ❌ [Telegram](https://docs.rsshub.app/routes/popular#telegram)

https://tgstat.com/ratings/channels

https://stackoverflow.com/questions/38104560/telegram-api-create-new-application-error

### [Lemmy](https://docs.rsshub.app/routes/popular#lemmy) (community) 
- use [stats](https://lemmy.ml/communities?listingType=All&sort=TopYear&page=1)

```
linux
selfhosted
technology (lemmy.world)
no stupid questions
you should know 
games
privacy
open source
fediverse
android
videos
anime
privacy guides
3dprinting
```

> TODO: expand the reddit-rss-top app to allow lemmy links too

### [Threads](https://docs.rsshub.app/routes/popular#threads) (user) 


### ❌ [TikTok](https://docs.rsshub.app/routes/social-media#tiktok) (user) 
- [broken](https://github.com/DIYgod/RSSHub/issues/14090)

### [X/Twitter](https://docs.rsshub.app/routes/social-media#x-twitter) (user) 
- can only grab media tweets
  - https://rsshub.app/twitter/user/sushio_/readable=1&onlyMedia=1&excludeReplies=1&includeRts=0

```
Gaxix
kunoichi3024
Dei_Septentrion
1TZAH
beetlemoses
csmgllz
derrickchewart
PaulC04
rezaafsharr
pdaguilar_
B378Unit
24Kenva
dolorsilentium
MarcelDeneuve
samdoesarts
ttguweiz
Alariko_
FabianWillisArt
DWDSGN
_gabrielpicolo

Lancer_RPG
ConcernedApe
iced_coffee_dev
ContraPoints
charliewinsmore
```

> can edit typescript file and see additional data to filter by. Like likes. Just need to `Exec=sleep 9999` then exec in install an editor, edit, then `npm start`

```js
[
  {
    bookmark_count: 0,
    bookmarked: false,
    created_at: 'Mon Feb 03 15:22:27 +0000 2025',
    conversation_id_str: '1886435085236552048',
    display_text_range: [ 0, 198 ],
    entities: {
      hashtags: [],
      symbols: [],
      timestamps: [],
      urls: [Array],
      user_mentions: []
    },
    favorite_count: 0,
    favorited: false,
    full_text: 'Just gonna leave this, with all the attn a performance last night at the grammy’s is getting … \n' +
      '\n' +
      'It was OK?\n' +
      '\n' +
      'But still very much appreciative of old school original here  😘 \n' +
      '\n' +
      'https://t.co/6X2b9YRTLh',
    is_quote_status: false,
    lang: 'en',
    possibly_sensitive: false,
    possibly_sensitive_editable: true,
    quote_count: 0,
    reply_count: 0,
    retweet_count: 0,
    retweeted: false,
    user_id_str: '40480103',
    id_str: '1886435085236552048',
    user: {
      following: false,
      can_dm: false,
      can_media_tag: false,
      created_at: 'Sat May 16 15:16:52 +0000 2009',
      default_profile: true,
      default_profile_image: false,
      description: 'Grandparent/cat-lady/nature worshipper. We’ve made a mess 4 our kids & grands.Let’s be a more empathetic species🙏Any names not capitalized in posts=0️⃣respect',
      entities: [Object],
      fast_followers_count: 0,
      favourites_count: 249515,
      followers_count: 1589,
      friends_count: 3001,
      has_custom_timelines: true,
      is_translator: false,
      listed_count: 5,
      location: 'Little Blue Jewel Planet',
      media_count: 2174,
      name: 'Still “Trying” 2 Remain an Eternal Optimist ☮️🟧😷',
      normal_followers_count: 1589,
      pinned_tweet_ids_str: [Array],
      possibly_sensitive: false,
      profile_banner_url: 'https://pbs.twimg.com/profile_banners/40480103/1726715800',
      profile_image_url_https: 'https://pbs.twimg.com/profile_images/1883885643081932800/eblRzrwE_normal.jpg',
      profile_interstitial_type: '',
      screen_name: 'Flywriter2',
      statuses_count: 38748,
      translator_type: 'none',
      verified: false,
      want_retweets: false,
      withheld_in_countries: []
    }
  }
]
```

### [Twitch](https://docs.rsshub.app/routes/popular#twitch) (channel video) 
- example `http://192.168.0.25:1200/twitch/video/39daph/archive`

### [YouTube](https://docs.rsshub.app/routes/popular#youtube) (channel) 

- example `http://192.168.0.25:1200/youtube/user/@JFlaMusic`

### ❌ [itch.io](https://docs.rsshub.app/routes/game#itch-io) (posts / dev. log) 

- can't follow a whole creator. Might be better to watch this feeds site https://itch.io/my-feed or find other RSS avenue


# Links
- [test xml](https://codebeautify.org/xmlviewer) (need to copy from network tab)