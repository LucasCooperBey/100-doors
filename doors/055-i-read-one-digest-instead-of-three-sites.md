# Door 55: I read one digest instead of three sites: a weekly finder for AI and tech meetups in the cities you list

- **Date:** November 29, 2026
- **Built:** November 18, 2026
- **Room:** Agents (5 of 7)
- **Gift:** [meetups-radar](https://github.com/SanDiegoAIStudio/meetups-radar)

## What it is

I read one digest instead of three sites. AI and tech meetups are split across three listing sites, and other events are mixed in. Reading the week means opening each site and sorting the list by hand.

meetups-radar is a shell script and a sorting step for the cities you list. It starts up to three kinds of Apify event scraper per city (Luma, Meetup and Eventbrite), and the sorting step writes a digest per city, a cross-city page and one JSON feed, and lists what it filtered out.

A live run needs an Apify account and a token, and bills that account under each actor's own pricing. The sorting step runs without an account on the shipped sample items, and the sample events are invented. The topic gate is keyword rules, so it misses some events and lets some through.

## Try it today

**The gift:**

[https://github.com/SanDiegoAIStudio/meetups-radar](https://github.com/SanDiegoAIStudio/meetups-radar)

Clone SanDiegoAIStudio/meetups-radar and run python3 normalize_events.py fixtures 2026-11-02 to sort the sample items without an account. A live run needs an Apify account and a token, and bills that account.
100 Doors to Recursion https://github.com/LucasCooperBey/100-doors
