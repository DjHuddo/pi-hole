# Aggressive Pi-hole Blocklist

A manually curated starter list for Pi-hole. It targets common advertising,
ad-tech, analytics, attribution and tracking domains.

## Files

- `blocklist.txt` — main aggressive domain list.
- `youtube-hardblock.txt` — optional YouTube-wide breakage list. It is **not**
  an ad-only list and can stop YouTube videos and other features from working.

## Add to Pi-hole

1. Push this repository to GitHub.
2. Open `blocklist.txt` in GitHub and select **Raw**.
3. Copy the raw URL. It should look like:
   `https://raw.githubusercontent.com/USERNAME/REPOSITORY/main/blocklist.txt`
4. In Pi-hole, open **Adlists** (Group Management → Adlists on older versions),
   paste the raw URL, add it, then update Gravity.

If you also want to hard-block YouTube, add the raw URL for
`youtube-hardblock.txt` as a second adlist.

## Important limitations

Pi-hole is a DNS blocker. It blocks domains, not individual URLs or page
elements. YouTube commonly serves advertising and video content through shared
Google/YouTube infrastructure, so there is no dependable DNS-only list that
removes all YouTube ads while preserving normal playback. The optional
YouTube file intentionally blocks shared service domains and may break
YouTube substantially.

This is a starter list, not a claim to contain every advertising domain.
Domain ownership and ad infrastructure change frequently. For much broader,
continuously maintained coverage, consider using one maintained upstream list
such as HaGeZi Multi Ultimate rather than stacking many overlapping lists:
https://github.com/hagezi/dns-blocklists

## Maintenance

Review the Pi-hole Query Log when something breaks. Remove or allowlist only
the specific domain needed for the affected service. Keep this repository's
list focused and update it periodically.
