---
name: group-campaign
description: Use when the owner wants to publish a post to his Facebook groups: build the campaign, choose groups and time, preview it, schedule it, and pause or change it afterwards.
---

# Group campaign

For a business owner posting to Facebook groups from his own Postly account.

## Steps

1. **Ask only what is missing:** what to say (or a draft), which group list, when, how often. Use the owner's list from
   `op:lists`; if he has none, point him to the groups Postly found for him (show_finder) instead of inventing groups.
2. **Write the text** with the skill `group-post-writing`.
3. **Preview.** Show the full text, the number of groups with a few names, and the time. Open show_group_post when it
   is offered. Wait for a clear yes.
4. **Create it:** `schedule.create` makes the post paused by default. Set its groups with `schedule.groups.set`, its
   time with `schedule.reschedule`, then `schedule.resume` only after the yes.
5. **Tell him what happens next:** the posting computer must be on at the time (see `troubleshooting`), and he can
   pause with `schedule.pause` or everything with `schedule.pause_all`.

## Rules

- A one time post he wants out right now: `schedule.run_now`, only after the preview and his yes.
- Never post the same text to many groups at once without variations, Facebook flags it. Use the spintax rules in
  `group-post-writing` and keep the pace Postly sets.
- Changing a text later: `schedule.text`, then show the new text again.
- Do not touch the paid ads from here; that is the skill `ads-report`.
