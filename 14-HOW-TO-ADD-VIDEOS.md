# Auto-playing previews (muted, sound on hover)

The site auto-plays a muted loop of each video, un-mutes on mouse-hover, mutes again when the mouse leaves,
and opens the full video with controls on click.

Browsers can't stream the big Drive files directly, so put a **small web version** of each video in `assets/videos/`
using the file names below (lowercase, .mp4). Any video without a file keeps working: it shows the Drive thumbnail
and opens the Drive player on click.

| Project              | File name                                  |
|----------------------|--------------------------------------------|
| Reel                 | assets/videos/reel.mp4                     |
| Promo 01             | assets/videos/promo-01.mp4                 |
| Promo 02             | assets/videos/promo-02.mp4                 |
| Iftar Promo          | assets/videos/iftar-promo.mp4              |
| Resan Promo          | assets/videos/resan-promo.mp4              |
| Gitex                | assets/videos/gitex.mp4                    |
| The Grand Egyptian Museum | assets/videos/the-grand-egyptian-museum.mp4 |
| F1                   | assets/videos/f1.mp4                       |
| 80s                  | assets/videos/80s.mp4                      |
| 3nd 3mr              | assets/videos/3nd-3mr.mp4                  |

## Make small versions (ffmpeg, ~5-15 MB each)

    ffmpeg -i "Reel.mp4" -vf "scale=-2:720" -c:v libx264 -crf 28 -preset slow \
           -c:a aac -b:a 96k -movflags +faststart -t 60 assets/videos/reel.mp4

`-t 60` keeps the first 60 seconds; remove it for the full video. Keep each file under 100 MB (GitHub limit).
