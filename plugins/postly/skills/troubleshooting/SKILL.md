---
name: troubleshooting
description: Use when a Postly post did not go out, a campaign is stuck or failed, or the owner asks why something was not published: the posting computer off, failed posts, Safe mode.
---

# Troubleshooting posting

Group posts are published by Postly's extension on the owner's own computer, from his own Facebook account.

## Check in this order

1. **Is the computer on?** Read `computer.timeline`. If it was off at the post's time, the post waited or was missed.
   Tell him: the computer and Chrome must be on, with Postly open, at the scheduled time.
2. **What happened?** Read `posting.history` (or show_posting_history): sent, failed, skipped, and the reason per
   campaign.
3. **Is it paused?** Read `op:schedule` for the post. A paused post, or a general pause, does not run. He resumes it
   himself in the queue of the Postly app (https://postly.solutions/app/?utm_source=postly-ai&utm_medium=plugin&utm_campaign=skill); nothing here resumes a post.

## Common causes

- **Computer off or asleep:** turn it on, keep it awake at posting times. Nothing is lost; he can turn the post on again in the app.
- **Failed posts:** usually a group that needs approval, closed posting, or a Facebook session that needs a new login.
  Tell him which groups failed from the history, not a guess.
- **Safe mode:** Postly's careful way of posting through the real Facebook composer. It is slower than Fast mode and
  that is normal. A new account starts in Safe mode on purpose. Do not tell him to switch it off to fix a failure.
- **Facebook asks to confirm it is him:** he must do it in Facebook himself, then resume the post in the app.

If none of this explains it, say what you saw and suggest he writes to Postly support (https://postly.solutions/en/?utm_source=postly-ai&utm_medium=plugin&utm_campaign=skill).
