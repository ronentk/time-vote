# Meeting poll maker

Sometimes the fastest way to schedule a meeting is to ask everyone to emoji vote in the group chat. This is a little tool that makes it easy to set up the vote.

**Live:** https://ronentk.me/time-vote/

## How it works

1. Click dates on a month calendar.
2. Drag across a half-hour grid to paint the times you can offer.
3. Choose the time zones to show.
4. Copy the generated emoji vote (one emoji per time slot, with times in each zone), or a plain bullet list.

You can edit the top line and swap the default colored dots for your own emojis. Your settings are saved in your browser's local storage; nothing is sent to a server.

It's a single static `index.html` with no build step or dependencies (aside from Google Fonts). To run it locally, open the file in a browser.

## Disclaimer

This project was coded with [Claude Code](https://claude.com/claude-code). It hasn't had a thorough human code review, so double-check the generated times and time zone conversions before sending a vote out.
