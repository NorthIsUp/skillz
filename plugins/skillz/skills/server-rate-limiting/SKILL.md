---
name: server-rate-limiting
description: When Claude API rate limits interrupt a session.
---

# server side time outs

whenever there is rate limiting you try again in 1 second. If it still fails not the current time, then retry every 10 seconds until you either succeed or have been trying for minutes
