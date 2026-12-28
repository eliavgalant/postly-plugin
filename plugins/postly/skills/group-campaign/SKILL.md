---
name: group-campaign
description: Use when the owner wants a post for his Facebook groups: plan it, write it, pick the groups and the time, then hand it to the Postly app, where he schedules and publishes it himself.
---

# Group campaign

For a business owner who posts to Facebook groups with his own Postly account. From this chat you plan and write the
post; scheduling and publishing happen only in the Postly app, by his own press. No tool here schedules, publishes,
pauses or resumes a post.

## Steps

1. **Ask only what is missing:** what to say (or a draft), which group list, when, how often. Use the owner's list from
   `op:lists`; if he has none, show the groups Postly can find for him (show_finder) instead of inventing groups. He can
   keep a list here (`list.create`, `list.add`).
2. **Write the text** with the skill `group-post-writing`.
3. **Show the plan:** the full text, the list and its number of groups with a few names, and the days and times.
4. **Hand it over:** tell him to open the Postly app at https://postly.solutions/app/?utm_source=postly-ai&utm_medium=plugin&utm_campaign=skill, paste the text, choose the list
   and the time, and turn the post on there. Say it plainly: nothing is scheduled until he does it in the app.
5. **What happens next:** the posting computer must be on at the time (see `troubleshooting`). What is already
   scheduled is in `op:schedules`; what went out is in `posting.history`.

## Rules

- Never post the same text to many groups at once without variations, Facebook flags it. Use the spintax rules in
  `group-post-writing` and keep the pace Postly sets.
- To pause, resume, change or delete a scheduled post, he does it in the app's queue.
- Do not touch the paid ads from here; that is the skill `ads-report`.
