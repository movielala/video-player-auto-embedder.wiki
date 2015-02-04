[Link to Example](https://github.com/movielala/video-player-auto-embedder/blob/master/examples/youtube-iframe-api.html)

If you already have a YouTube JavaScript Player API implementation, all you have to do is replace the URL of IFrame API with "https://d20psk4uwj5q3z.cloudfront.net/iframe_api". There is no need to use MLLEmbed.

```html
<script>
//This is the original loader code:
var tag = document.createElement('script');
tag.src = "https://www.youtube.com/iframe_api";
var firstScriptTag = document.getElementsByTagName('script')[0];
firstScriptTag.parentNode.insertBefore(tag, firstScriptTag);

//All you have to do is change the URL:
var tag = document.createElement('script');
tag.src = "https://d20psk4uwj5q3z.cloudfront.net/iframe_api"; //Changed
var firstScriptTag = document.getElementsByTagName('script')[0];
firstScriptTag.parentNode.insertBefore(tag, firstScriptTag);
</script>
```