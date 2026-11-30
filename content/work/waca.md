---
title: WACA, TACA and Eden
rank: 3
dates: Feb 2026 to now
role: built and run alone, for the OCL cricket community
proof: '110'
proofLabel: users, 53% back next day
headline: Digit cricket, umpired by a bot.
line: Kerala's OCL groups play cricket with two numbers per ball. TACA umpires the match inside Telegram and Eden keeps every scorecard, stat and leaderboard.
stack: Python, FastAPI, SQLite, Telegram Bot API, WhatsApp Cloud API, Svelte 5 (PWA), Oracle Cloud
links:
  - label: Play TACA on Telegram
    href: https://t.me/ocl_umpire_bot
  - label: Open Eden
    href: https://wacabot.duckdns.org/app
---

## The game

OCL digit cricket is played in chat groups. The bowler and the batter each pick a number. If they match, the batter is out. If not, the batter's number is the runs. Every ball used to wait on a human scorekeeper doing the sums, and every group filled up with people asking for the score.

## WACA

WACA started as a WhatsApp umpire bot. WhatsApp's official API cannot post into groups, and no unofficial client is safe from bans, so WACA was built DM only: it talks to each player privately and a human umpire relays the result to the group. It runs tosses, innings, overs, timeouts and substitutions, and keeps a live public scoreboard with names only, never phone numbers.

## TACA

TACA moves the game to Telegram, where a bot can run the whole match inside the group. Play solo against the bot, challenge a friend one on one or to a series, or run a full group match, with both numbers kept blind until the ball resolves, so nobody can argue with the result. 110 people joined in the first weeks, 53% came back the next day, and players average about 8 games each.

## Simple outside, heavy inside

To a player it is two numbers and a scorecard. Underneath is a full match engine: toss, innings, overs, ball by ball or over by over, super overs for ties, best-of series, timeouts and walkovers, all as one state machine. Every live match is saved to SQLite as it goes, so a restart never loses a game in progress. Over 1,000 tests guard it, and a nightly release job runs them, waits for live matches to finish, deploys, and rolls back on its own if the health check fails.

## Solo mode reads you

Players think they pick numbers at random. They don't: openers repeat, some climb one step at a time, bowlers lean on six, and pressure in a chase changes what people pick. The solo bot learns each player's habits from their recent matches, on top of a population profile rebuilt from live play, and uses it at Easy, Medium and Hard. On 37,823 real labelled balls it calls the next ball-by-ball digit 22.6% of the time for batters and 38.3% for bowlers, against 16.7% for a blind guess.

## Watching how it is used

Every match logs events: created, completed, bad inputs, messages that failed to send. A private dashboard shows where new players came from, who invited them, daily and weekly actives, and new against returning players, so decisions come from numbers, not guesses.

## Eden

Eden is the web app for the community: profiles, career stats, leaderboards, head-to-head records and full scorecards, with a login code from the bot. It is a progressive web app, so it installs to the home screen and updates itself. It is also my first Svelte app: I picked up Svelte for this instead of reaching for React again.
