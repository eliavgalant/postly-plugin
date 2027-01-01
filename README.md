# Postly plugin for Claude

English first, Hebrew below. Version 0.1.33.

Postly for business owners: plan and write your Facebook group posts, follow leads and read the ads report from Claude, on your own Postly account.

## Claude Code

```
/plugin marketplace add eliavgalant/postly-plugin
/plugin install postly@postly-plugin
```

On Claude Code 2.1.275 or later one line does both:
`/plugin install postly --marketplace eliavgalant/postly-plugin`

Then sign in to Postly when Claude asks. The plugin only reaches your own Postly account.

## claude.ai, Claude Desktop and the Claude phone app

1. Add the connector: Settings > Connectors > Add custom connector, name `Postly`, URL:
   `https://cjukxysdcjzweohukrqc.supabase.co/functions/v1/account-ops/mcp`
   Sign in to Postly when asked. A connector added on the web reaches the phone app too.
2. Optional, the skills: download the zips from the latest release (https://github.com/eliavgalant/postly-plugin/releases/latest) and upload each one in
   Customize > Skills > + > Upload a skill. `postly.zip` is the main one. A skill works only with the connector.

## Gemini CLI

```
gemini extensions install https://github.com/eliavgalant/postly-plugin
```

Then sign in to Postly the first time Gemini uses it (`/mcp` lists it).

## What is inside

`plugins/postly/`: the connector (`.mcp.json`), the skills (`skills/`) and three Claude Code commands
(`/postly:campaign`, `/postly:leads`, `/postly:report`). This repo is published automatically from Postly's own code;
changes made here are overwritten. At the root, `gemini-extension.json` and `GEMINI.md` are the Gemini CLI extension.

Support: [postly.solutions](https://postly.solutions/en/?utm_source=postly-ai&utm_medium=plugin&utm_campaign=readme). License: MIT, Lead Alert, LLC.

---

## התוסף של Postly ל-Claude

Postly לבעלי עסקים: תכנון וכתיבה של פוסטים לקבוצות בפייסבוק, מעקב אחרי פניות וקריאת דוח הממומן, בחשבון ה-Postly שלך.

### ב-Claude Code

```
/plugin marketplace add eliavgalant/postly-plugin
/plugin install postly@postly-plugin
```

בגרסה 2.1.275 ומעלה של Claude Code שורה אחת עושה את שניהם:
`/plugin install postly --marketplace eliavgalant/postly-plugin`

אחר כך מתחברים ל-Postly כש-Claude מבקש. התוסף מגיע רק לחשבון ה-Postly שלך.

### ב-Gemini CLI

```
gemini extensions install https://github.com/eliavgalant/postly-plugin
```

אחר כך מתחברים ל-Postly בפעם הראשונה ש-Gemini משתמש בו (`/mcp` מציג אותו).

### ב-claude.ai, באפליקציה למחשב ובאפליקציה לטלפון

1. מוסיפים את המחבר: Settings > Connectors > Add custom connector, השם `Postly`, והכתובת:
   `https://cjukxysdcjzweohukrqc.supabase.co/functions/v1/account-ops/mcp`
   מתחברים ל-Postly כשמתבקשים. מחבר שהוסף באתר מגיע גם לאפליקציה בטלפון.
2. לא חובה, הסקילים: מורידים את קובצי ה-zip מהגרסה האחרונה (https://github.com/eliavgalant/postly-plugin/releases/latest) ומעלים כל אחד ב-
   Customize > Skills > + > Upload a skill. הקובץ `postly.zip` הוא הראשי. סקיל עובד רק יחד עם המחבר.

הריפו הזה מתעדכן אוטומטית מהקוד של Postly, ושינוי שנעשה כאן יימחק.

תמיכה: [postly.solutions](https://postly.solutions/he/?utm_source=postly-ai&utm_medium=plugin&utm_campaign=readme). רישיון: MIT, Lead Alert, LLC.
