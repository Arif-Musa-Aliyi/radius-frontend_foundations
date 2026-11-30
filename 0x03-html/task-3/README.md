# Task 3 Documentation

## Why the table is real data

The table contains actual course scheduling information used by AR Training Center. It shows course names, days, and training times that can be understood by visitors and screen readers.

## What scope tells a screen reader

The `scope="col"` attribute identifies column headers while `scope="row"` identifies row headers. This helps screen readers associate each data cell with the correct heading and improves accessibility.

## Why figure and figcaption are better than a div with an image and paragraph

The `figure` and `figcaption` elements provide semantic meaning by linking an image with its description. Assistive technologies can better understand the relationship between the content and its caption.

## What visitors see when the browser cannot play the video

Users will see fallback text explaining that the browser does not support video playback along with a download link to access the video file directly.

## Media Sources

- classroom.jpg – Unsplash (free license)
- computer-lab.jpg – Unsplash (free license)
- training-tour.mp4 – Personal recording or freely licensed media
- welcome.mp3 – Personal recording or freely licensed media

## Why iframe sources must be trusted

An iframe loads content from another source. Using trusted sources reduces security risks and ensures the content displayed is reliable and appropriate for visitors.
