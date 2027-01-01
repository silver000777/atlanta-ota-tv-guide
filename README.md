# Atlanta · Marietta OTA TV Guide

A small static TV listings site for the Atlanta, Georgia broadcast market.

## Data
The site reads the EPGTalk **US Local** XMLTV feed:
`https://raw.githubusercontent.com/acidjesuz/EPGTalk/master/US_local_guide.xml.gz`

EPGTalk documents the US Local guide as covering 140+ local markets, including Atlanta, with a rolling 72-hour schedule. EPGTalk updates its US Local data daily. The browser downloads and decompresses the feed, then displays local channel listings in Eastern Time. The guide contains schedules only; it does not provide video streams.

## Deploy
GitHub Actions deploys the static site to GitHub Pages on pushes and once daily. In the repository, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions** if it is not already selected.

After the first successful deployment, the site will be available at:
https://silver000777.github.io/atlanta-ota-tv-guide/

## Notes
- The channel shortlist starts with Atlanta station callsigns; choose **All channels in local feed** to browse the entire EPGTalk local feed.
- Schedule availability and channel identifiers depend on the upstream XMLTV source.
- This project is independent and is not affiliated with EPGTalk or local broadcasters.
