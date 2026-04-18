# ( Tujuan Utama!) 

Buat Music Player! 
kira kira Fiturnya : 
- user nyari judul lagu, misal rumah ke rumah! 
- User pilih yang mana lagunya
- user milih salah satu lagu 
- user bisa dengarkan music, pastikan musicnya tetap berjalan walaupun keluar dari browser atau gimana, sediakan opsi download music! 


Gunakan Api saya untuk cari lagu dan putar lagunya : 

gunakan Api ini untuk searchnya : 
https://api.nexray.web.id/search/spotify?q=${text} 
penjelasan : ${text} adalah nama lagu yang di cari user yang mau di putar dan di tampilkan hasil search nya : misal Cari Alex jadi dia : https://api.nexray.web.id/search/spotify?q=Alex

respon api : 

{
  "status": true,
  "author": "NexRay",
  "result": [
    {
      "title": "Alex Warren - Ordinary",
      "artist": "Alex Warren",
      "duration": "3:07",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b273457cfd5a54720ab3b0820064",
      "popularity": 90,
      "album": "Ordinary",
      "release_date": "2025-02-07",
      "url": "https://open.spotify.com/track/6qqrTXSdwiJaq8SO0X2lSe"
    },
    {
      "title": "Alex Warren - FEVER DREAM",
      "artist": "Alex Warren",
      "duration": "2:33",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b273e98fb90ec2e15c005a0b6f7f",
      "popularity": 92,
      "album": "FEVER DREAM",
      "release_date": "2026-02-26",
      "url": "https://open.spotify.com/track/7ogpGbKc4Io6NCU6ydxXwZ"
    },
    {
      "title": "Leslie Odom Jr. - Alexander Hamilton",
      "artist": "Leslie Odom Jr.",
      "duration": "3:57",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b273d72fb5571087bca0a2fed008",
      "popularity": 75,
      "album": "Hamilton (Original Broadway Cast Recording)",
      "release_date": "2015-09-25",
      "url": "https://open.spotify.com/track/4TTV7EcfroSLWzXRY6gLv6"
    },
    {
      "title": "Alex G - Harvey",
      "artist": "Alex G",
      "duration": "1:40",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b273010f9ec0935571f6760f4405",
      "popularity": 73,
      "album": "DSU",
      "release_date": "2014-06-17",
      "url": "https://open.spotify.com/track/3XUqkTZBYQr3Nj0nifAW2S"
    },
    {
      "title": "alexgoffline - nintendo 64",
      "artist": "alexgoffline",
      "duration": "2:59",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b2737650cd7e6cface91cf85bb9b",
      "popularity": 73,
      "album": "nintendo 64",
      "release_date": "2024-11-27",
      "url": "https://open.spotify.com/track/4yIOd5HapcisNfepM7FGKv"
    },
    {
      "title": "alex_g_offline - I Wait for You",
      "artist": "alex_g_offline",
      "duration": "2:38",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b273072e2599e77865ae194b8345",
      "popularity": 77,
      "album": "1234",
      "release_date": "2023-07-09",
      "url": "https://open.spotify.com/track/7EDcAz6iuKSkxH4VcC3Oko"
    },
    {
      "title": "Alex Warren - Eternity",
      "artist": "Alex Warren",
      "duration": "3:10",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b273d6371b93dc556ff52b4cd945",
      "popularity": 87,
      "album": "You'll Be Alright, Kid",
      "release_date": "2025-07-18",
      "url": "https://open.spotify.com/track/6wHpLMmp98aHcV8L1JFrj8"
    },
    {
      "title": "alexgoffline - not anywhere",
      "artist": "alexgoffline",
      "duration": "2:06",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b273c212914f7a801debb9df90ba",
      "popularity": 74,
      "album": "not anywhere",
      "release_date": "2025-03-14",
      "url": "https://open.spotify.com/track/7Kxir3VuFzvFDDsrUXuISf"
    },
    {
      "title": "Alex G - Mary",
      "artist": "Alex G",
      "duration": "3:18",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b273967a4c16d8a54f634979cceb",
      "popularity": 72,
      "album": "Trick",
      "release_date": "2012-11-05",
      "url": "https://open.spotify.com/track/4p9iQNEmsIGkB6eG8Val8n"
    },
    {
      "title": "Alex G - Sarah",
      "artist": "Alex G",
      "duration": "2:56",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b273967a4c16d8a54f634979cceb",
      "popularity": 73,
      "album": "Trick",
      "release_date": "2012-11-05",
      "url": "https://open.spotify.com/track/4HuiEuJ7ZW8jewUuZBg6sk"
    },
    {
      "title": "alex_g_offline - Pretend",
      "artist": "alex_g_offline",
      "duration": "5:60",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b273072e2599e77865ae194b8345",
      "popularity": 76,
      "album": "1234",
      "release_date": "2023-07-09",
      "url": "https://open.spotify.com/track/0tGqk0HlYMQ16aj7yJwleF"
    },
    {
      "title": "alex_g_offline - Break",
      "artist": "alex_g_offline",
      "duration": "2:57",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b273072e2599e77865ae194b8345",
      "popularity": 75,
      "album": "1234",
      "release_date": "2023-07-09",
      "url": "https://open.spotify.com/track/4Rsv5fRmgTH88RLp7xN5sz"
    },
    {
      "title": "alexgoffline - east coast",
      "artist": "alexgoffline",
      "duration": "2:31",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b2739b693385ec8487fe82dd5b5e",
      "popularity": 72,
      "album": "east coast",
      "release_date": "2024-11-27",
      "url": "https://open.spotify.com/track/3PfP2ESY88v8ElWGkAIcz4"
    },
    {
      "title": "Alex Warren - Bloodline",
      "artist": "Alex Warren",
      "duration": "3:02",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b273d6371b93dc556ff52b4cd945",
      "popularity": 84,
      "album": "You'll Be Alright, Kid",
      "release_date": "2025-07-18",
      "url": "https://open.spotify.com/track/2qPQcfUgizNDOIv1orkTAd"
    },
    {
      "title": "Alex Warren - Carry You Home",
      "artist": "Alex Warren",
      "duration": "2:47",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b2738d18d73bbfc8985d52865edf",
      "popularity": 86,
      "album": "You'll Be Alright, Kid (Chapter 1)",
      "release_date": "2024-09-26",
      "url": "https://open.spotify.com/track/1wOp7yTVyH176bW1z9WAiv"
    },
    {
      "title": "Alex Warren - Burning Down",
      "artist": "Alex Warren",
      "duration": "2:59",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b273afb86a7d54bdd7d0c5db16e9",
      "popularity": 67,
      "album": "Burning Down",
      "release_date": "2024-09-20",
      "url": "https://open.spotify.com/track/7gxQXemQ5MBeK9PUrKRtfV"
    },
    {
      "title": "Alex Warren - Ordinary (feat. Luke Combs) - Live from Lollapalooza",
      "artist": "Alex Warren",
      "duration": "3:25",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b2735954a948f43439d7ade3175b",
      "popularity": 80,
      "album": "Ordinary (feat. Luke Combs) - Live from Lollapalooza",
      "release_date": "2025-08-07",
      "url": "https://open.spotify.com/track/544MbvxR6BADypONwJlZAp"
    },
    {
      "title": "Aventura - Alexandra",
      "artist": "Aventura",
      "duration": "4:05",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b2734ced2cec7470960ad2385da7",
      "popularity": 59,
      "album": "Generation Next",
      "release_date": "1999",
      "url": "https://open.spotify.com/track/5KGRgP2TIoQy5JGi5MFm7Z"
    },
    {
      "title": "Alex Warren - Ordinary",
      "artist": "Alex Warren",
      "duration": "3:07",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b2738d18d73bbfc8985d52865edf",
      "popularity": 92,
      "album": "You'll Be Alright, Kid (Chapter 1)",
      "release_date": "2024-09-26",
      "url": "https://open.spotify.com/track/2RkZ5LkEzeHGRsmDqKwmaJ"
    },
    {
      "title": "Hans Zimmer - Alex On The Spot",
      "artist": "Hans Zimmer",
      "duration": "1:59",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b2734fa16ce4d3cf85624dd4dd30",
      "popularity": 57,
      "album": "Madagascar: Escape 2 Africa (Music From The Motion Picture)",
      "release_date": "2008-11-04",
      "url": "https://open.spotify.com/track/0RWdt99zIBgOp517fywDtT"
    }
  ],
  "timestamp": "2026-04-17T13:32:58.086Z",
  "response_time": "806ms"
}



Setelah itu masuk ke tahap ini bagian Detail Lagu dan putar lagu, dan juga bagian bisa download lagunya! 

gunakan api : 
https://api.nexray.web.id/downloader/spotify?url=${url}
bagian ${url} itu bagian url Spotify tracknya misal ; https://open.spotify.com/track/0RWdt99zIBgOp517fywDtT

respon : 
{
  "status": true,
  "author": "NexRay",
  "result": {
    "title": "Alex On The Spot",
    "artist": "Hans Zimmer",
    "url": "https://rapid.spotidown.app/v2?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJmaWxlbmFtZSI6IkFsZXggT24gVGhlIFNwb3QgLSBIYW5zIFppbW1lciIsImlhdCI6MTc3NjQzMjkxNywiZXhwIjoxNzc2NDM2NTE3LCJ1cmwiOiJObEJOUkRaNk4wSlNWa1Z6VkVOQlJGSXZWblpZU0VGd1dWVkxUbkZaWlhrelV6SkJOU3Q0ZFd4UldEUmthMDlEVldJclJXTklNbVIyS3pkQ1ptNTJVa2RCT0ZoWmNHVk9TaXRMYWpNM1pFUkZlakIwU1dNdlZEWlpOVFJVYkM5S1JFdzNibXhSTjJSbk4wWXJRakZaVXpObFEwRlZlbWhyYkdoNlEzWnVUM2xEZUdGUk0zUXlkSGRsYWt0WWIzTjJiRlZ5ZVhjMlNFcENUM3BQYURKSk16SktkRkF3WWxSQ2VURkZORVJ0V210aVJWRktLMWhQWkVadlFXZEZaRU56V0ZsV0wzSnNiWGswUXpKb1lUSkdPQzhyWjI5M1RsZHFiVXMzVERWd1ExcDZPWFpVVFVGVFYyazVPWGgxYkZkdVRFbFNaakI0VlUxd1ZHOXJiaTlHVkhwdE1rZGlhSFpLZVdrMVRtMVBWVmx2VG1KakwwOXpjbmQyTmxrdk5tRktlRFZGYlN0RlYxSnVPVkUwU1RCWmJuSkJhbUYxTkVSTGJtNXFaRFJDVmxaQ1QxTTJTMUJaTTFjeGEwNW5TVUZMWlVKNVV5czBSRGRXUkRreFZUQnRValppSzNGdmFHOW1OMmh6TkdKaFJraGpkekIyZUVFNFpXNUZTREYxWWxCTU56aHdhMlZsZWxkdlJGZzBUV0ZUWkUxWU9GUkplbEUzZUVOU1QwbExXRVEzVDJoRVJIcE5jR1JwVTJsd2NTdDFiMDFoYVd4WFZrNDJWR0ZCTkVJME9GaFlSMWREVlVSWVMyeExlbEJ5ZVhOdVRtbENaWE5PVEZGVWF6UlRRMFpHVVRVM1QwUkdWVmh2Ym1SdVNtcGxXVXQyZEZacWVpOVhPVXhtYkRoSFVGZHFTakZWYWtKcE5XZ3dlRm8wUmpNeldUbFJNV1pQWlhneU9IWkZjSEl2VVVSS1UzTXdXQ3RrU2pSblBRPT0ifQ.gOszNLio3rsV0HB5LA_wGmo1gUwbnJZhUzeVK8ZPqro"
  },
  "timestamp": "2026-04-17T13:35:18.000Z",
  "response_time": "3131ms"
}



Butuh cors? Gunakan Cors : 
https://cors.guardianmarx.workers.dev/px?url=${text} misal : https://cors.guardianmarx.workers.dev/px?url=https://api.nexray.web.id/search/spotify?q=fuz

response :
{
  "status": true,
  "author": "NexRay",
  "result": [
    {
      "title": "Skrillex - fuze",
      "artist": "Skrillex",
      "duration": "3:09",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b273976d5f5d9447d39b47066784",
      "popularity": 56,
      "album": "fuze",
      "release_date": "2025-10-24",
      "url": "https://open.spotify.com/track/5UZIVxzI4UyrSbg3ZLTGTH"
    },
    {
      "title": "Parry Gripp - Fuzzy Fuzzy Cute Cute",
      "artist": "Parry Gripp",
      "duration": "0:38",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b273d5803f83b3d5466232f02d0c",
      "popularity": 44,
      "album": "Parry Gripp Mega-Party (2008 - 2012)",
      "release_date": "2013-02-26",
      "url": "https://open.spotify.com/track/3kPnYC0gz4r5dajsqndlTo"
    },
    {
      "title": "clvst - FUZZ - Slowed",
      "artist": "clvst",
      "duration": "1:36",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b27391de5b89fedec8bb09306457",
      "popularity": 51,
      "album": "FUZZ",
      "release_date": "2025-04-11",
      "url": "https://open.spotify.com/track/1sAkLDCpcLsaBxlb2ZtzkJ"
    },
    {
      "title": "Randy Rogers Band - Fuzzy",
      "artist": "Randy Rogers Band",
      "duration": "3:20",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b27310959c0a81b3350e4215ce23",
      "popularity": 46,
      "album": "Trouble",
      "release_date": "2013-01-01",
      "url": "https://open.spotify.com/track/03KvM5ZGtTvl1qaK73g5wN"
    },
    {
      "title": "clvst - FUZZ - Super Slowed",
      "artist": "clvst",
      "duration": "1:46",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b27391de5b89fedec8bb09306457",
      "popularity": 47,
      "album": "FUZZ",
      "release_date": "2025-04-11",
      "url": "https://open.spotify.com/track/6zC3mrYA3kYE1c1t8bp8WT"
    },
    {
      "title": "ivri - FUZZY",
      "artist": "ivri",
      "duration": "2:32",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b273585518a52e54e0d76c14bcc4",
      "popularity": 53,
      "album": "the theory of you",
      "release_date": "2025-08-14",
      "url": "https://open.spotify.com/track/2a8RjPFy8mJWuAC8ptjsXh"
    },
    {
      "title": "Dayglow - Can I Call You Tonight?",
      "artist": "Dayglow",
      "duration": "4:39",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b2735160eaecb31b739ea1c2eaa5",
      "popularity": 78,
      "album": "Fuzzybrain",
      "release_date": "2019-11-14",
      "url": "https://open.spotify.com/track/61OJxhoY3Ix50rYVKo8zRK"
    },
    {
      "title": "clvst - FUZZ",
      "artist": "clvst",
      "duration": "1:18",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b27391de5b89fedec8bb09306457",
      "popularity": 34,
      "album": "FUZZ",
      "release_date": "2025-04-11",
      "url": "https://open.spotify.com/track/6lPL9qDJOveOSDFVgUtD2P"
    },
    {
      "title": "Dayglow - Fuzzybrain",
      "artist": "Dayglow",
      "duration": "3:39",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b2735160eaecb31b739ea1c2eaa5",
      "popularity": 51,
      "album": "Fuzzybrain",
      "release_date": "2019-11-14",
      "url": "https://open.spotify.com/track/5sVXCez77vrBgDoeJKfv4U"
    },
    {
      "title": "Fuzzy Butt Bassel - Three F's",
      "artist": "Fuzzy Butt Bassel",
      "duration": "2:19",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b273d98521a176be021a7e3c9f4e",
      "popularity": 55,
      "album": "Three F's",
      "release_date": "2025-10-20",
      "url": "https://open.spotify.com/track/5IS6Pz6gci05D9ofgCHXKP"
    },
    {
      "title": "Skrillex - fuze",
      "artist": "Skrillex",
      "duration": "3:09",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b273701a7e74083f260c10e772b0",
      "popularity": 44,
      "album": "hit me where it hurts x",
      "release_date": "2025-11-21",
      "url": "https://open.spotify.com/track/1jQYlnaXtYfX4eVGT0V5mt"
    },
    {
      "title": "grentperez - Fuzzy Feeling",
      "artist": "grentperez",
      "duration": "2:56",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b2735ab6a1f6a0b18affe5c2886b",
      "popularity": 51,
      "album": "Backflips in a Restaurant",
      "release_date": "2025-03-28",
      "url": "https://open.spotify.com/track/2S6Ipil5uGPf3ZaFd4Hkto"
    },
    {
      "title": "The Countdown Kids - Fuzzy Wuzzy",
      "artist": "The Countdown Kids",
      "duration": "1:39",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b273db8611517c291d021246fa24",
      "popularity": 18,
      "album": "30 Toddler Songs (for ages 2+)",
      "release_date": "2002-05-22",
      "url": "https://open.spotify.com/track/4oytgIaq0Z6U9lR9jndRER"
    },
    {
      "title": "grentperez - Fuzzy Feeling",
      "artist": "grentperez",
      "duration": "2:56",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b273cfc38bc32ee664ca1cf60ef0",
      "popularity": 46,
      "album": "Fuzzy Feeling",
      "release_date": "2024-09-19",
      "url": "https://open.spotify.com/track/6UX55FQuFq4q8jtIijZDRv"
    },
    {
      "title": "Grant Lee Buffalo - Fuzzy",
      "artist": "Grant Lee Buffalo",
      "duration": "4:53",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b273ee9f3b429928a49bcdebb9db",
      "popularity": 52,
      "album": "Fuzzy",
      "release_date": "1993-02-23",
      "url": "https://open.spotify.com/track/3Z9bMAaCLvkcvkUealsvXB"
    },
    {
      "title": "Taylor Swift - Who’s Afraid of Little Old Me?",
      "artist": "Taylor Swift",
      "duration": "5:34",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b2735076e4160d018e378f488c33",
      "popularity": 71,
      "album": "THE TORTURED POETS DEPARTMENT",
      "release_date": "2024-04-18",
      "url": "https://open.spotify.com/track/36t6frENUtCYKuZus6aYDO"
    },
    {
      "title": "Taylor Swift - Who’s Afraid of Little Old Me?",
      "artist": "Taylor Swift",
      "duration": "5:34",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b2738ecc33f195df6aa257c39eaa",
      "popularity": 73,
      "album": "THE TORTURED POETS DEPARTMENT: THE ANTHOLOGY",
      "release_date": "2024-04-19",
      "url": "https://open.spotify.com/track/2d8UxVNhJinc8uat9PoM9y"
    },
    {
      "title": "The Jackson 5 - Who's Lovin' You",
      "artist": "The Jackson 5",
      "duration": "3:56",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b27316aaf05fe82237576a7d0e38",
      "popularity": 66,
      "album": "Diana Ross Presents The Jackson 5",
      "release_date": "1969-12-18",
      "url": "https://open.spotify.com/track/6cZrsaNb4Zo9E5KHk7gcz5"
    },
    {
      "title": "Royel Otis - who’s your boyfriend",
      "artist": "Royel Otis",
      "duration": "2:53",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b27349fab21f824cbecbec65299b",
      "popularity": 72,
      "album": "hickey",
      "release_date": "2025-08-21",
      "url": "https://open.spotify.com/track/2TugrDKkd55mfVOMVZsfO8"
    },
    {
      "title": "Shania Twain - Whose Bed Have Your Boots Been Under?",
      "artist": "Shania Twain",
      "duration": "4:25",
      "thumbnail": "https://i.scdn.co/image/ab67616d0000b27397c04b4a131dc95ce5e83107",
      "popularity": 62,
      "album": "The Woman In Me",
      "release_date": "1995-01-01",
      "url": "https://open.spotify.com/track/0vtvjbeDqVSDl9rdpaQK6N"
    }
  ],
  "timestamp": "2026-04-17T13:37:35.304Z",
  "response_time": "863ms"
}


#( Pastikan) : 
1. Ui/Ux Tidak pasaran dan biasa di gunakan oleh ai atau buatan kecerdasan buatan warna pasaran yang aneh 
2. Gunakan Taiwaild Css agar bagus, pemilihan warna css yang bagus dan Fitur lengkap
3. astikan Semua Fitur aman dan bagus! 
4. Pastikan Ada Toolbar jika bisa! 
5. Pastikan Tidak Ada Eror, Teliti Dengan Serius! 
6. Pastikan mirip Spotify apalagi music card, detail song dan semuanya!
8. PWA Support: Website bisa diinstall sebagai aplikasi, PWA: Manifest + Service Worker, bisa diinstall
Pastikan Kamu Buat Plan Dulu Dan workflow! Buat Website! Saya Serahkan ke kamu untuk perancaanaan selanjutnya! 