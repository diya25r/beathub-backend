1. Why did you reference Songs in the Playlist instead of embedding them?

Songs are referenced instead of embedded to avoid duplicating song data in multiple playlists. 
If a song appears in many playlists, referencing allows us to store the song once and reuse it. 
This improves database efficiency and reduces storage redundancy.

2. Why did you reference the Artist in the Song model?

A song belongs to a specific artist. Referencing the Artist allows us to easily fetch all songs by a particular artist and maintain a relationship between songs and artists without duplicating artist information.