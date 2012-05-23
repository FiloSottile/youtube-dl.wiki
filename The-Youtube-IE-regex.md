The regex that reads the YouTube URLs at `youtube-dl` is pretty complex to read but it might be a really good example for mid-experienced learners, so let's break it in pieces and analyze it!

    ^(

This starts our trip, or our line ;)

      (?:https?://)?

http:// or https:// or nothing (`(?:...)` means a group without back-reference) 
 
      (?:youtu\.be/|(?:\w+\.)?youtube(?:-nocookie)?\.com/)

the different domains and the first slash; youtube.com with any or none subdomain  

      (?!view_play_list|my_playlists|artist|playlist)

exclude playlists (`(?!...)` is a negative lookaroud -> do not match if group is found)  

      (?:

the different possible parts of URL before the ID  

        (?:v|embed|e)/

something like http://youtube.com/v/ID  

      |
        (?:watch(?:_popup)?(?:\.php)?)?

the watch keyword, optional  

        (?:\?|#!?)

start of cgi parameters or hashbang, required if `v=` is used  

        (?:.+&)?

any number of other parameters  

        v=

our ID parameter name

      )?

make the preambles optional: accept also URL/ID like www.youtube.com/ID

    )?

all up to here is optional in block: accept also plain ID  

    ([0-9A-Za-z_-]+)

here we are, the ID; made of some letters, numbers and - or _  

    (?(1).+)?

if we found the ID (`(?(1)...)`) then accept anything else that follows  

    $

that's all folks, end of the line!