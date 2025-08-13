ACF data structures can change over time. Scripting a migration can be tricky in large changes, so sometimes we’ll have to check things manually. If an older revision is available, it can be parsed to extract matching `field_{id}` numbers, which can then be referenced to populate the newly structured fields. 

Here is an example of an old block data structure compared to a newer one. 

## Old Structure

```html
<!-- wp:acf/video {"name":"acf/video",
"data":
  {
  "video_title":"Title",
  "_video_title":"field_62fd652a805a4",
  "video_source":"youtube",
  "_video_source":"field_62fd65427a814",
  "video_youtube_video_id":"XXXXXXX",
  "_video_youtube_video_id":"field_62fd652a805e9",
  "video_video_poster":"0",
  "_video_video_poster":"field_62fd652a80630",
  "video":"",
  "_video":"field_6262d57d92d65",
  "media_caption_toggle":"1",
  "_media_caption_toggle":"field_6261ac2c2c78f",
  "media_caption":"...",
  "_media_caption":"field_6261ac2c31caf"
  },
...
} /-->
```

## New Structure

```html
<!-- wp:acf/video {"name":"acf/video",
"data":
  {
  "field_6262d57d92d65":
  {
    "field_6262d57d92d65_field_62fd652a7f702":
    {
      "field_62fd652a805a4":"Title",
      "field_62fd65427a814":"youtube",
      "field_62fd652a805e9":"XXXXXXX",
      "field_62fd652a80630":"0"
    }
  },
  "field_6261ac2c2c78f":"1",
  "field_6261ac2c31caf":"..."
  },
...
} /-->
```