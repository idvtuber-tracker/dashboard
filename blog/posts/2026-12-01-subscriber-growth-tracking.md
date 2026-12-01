---
title: "Subscriber Growth Tracking, Five New Groups, and What's Next"
date: 2026-12-01
slug: subscriber-growth-tracking
excerpt: "Subscriber growth tracking arrives on the dashboard, five new groups join the roster, and a revamped list is coming to channel pages."
tags: [update, feature, roster, organization]
---

It has been a busy month for the tracker. The headline is a feature that will complement the existing data and deepen the future analysis: **subscriber growth tracking**. Along the way, five new groups joined the dashboard, and there is a clear plan for the next round of updates as we head into a new year.

## New: subscriber growth tracking

Until now, the dashboard showed a channel's subscriber count as a single number, a snapshot with no history. Now you can see how a channel is actually growing.

### How it works

A new, separate collector runs once a day and records the subscriber count for every tracked channel (roughly 300 of them). Each channel gets one snapshot per day, which means growth can be measured over any window: a week, a month, or longer.

Keeping this separate from the livestream tracker was deliberate. Livestream polling runs all day at short intervals. Subscriber counts only need a daily check, so the two jobs don't compete for time or API quota.

### Where you'll see it

**A dedicated growth page for every channel.** Rather than crowd the channel page, each channel now links to its own subscriber growth page. It shows a combined chart: bars for the daily change and a line for the total subscriber count, over the latest 30 or 90 days.

**Growth at a glance on organisation pages.** Each organisation card now carries a two-tone "SUBS" pill showing the change in subscribers, and the combined subscriber change for the whole organisation is shown alongside it. A new **Growth 30d** sort chip lets you rank channels by how fast they are growing.

The pill and the combined delta follow the existing range chips. They show for **7D** and **30D**, and are hidden on **ALL**, since a growth figure over the entire tracking history isn't a comparable number.

### A note on precision

Subscriber counts come from the YouTube Data API, which rounds public counts rather than reporting exact figures. For small channels that is rarely noticeable. For very large channels, day-to-day changes can look flat and then jump. Read the trend over weeks rather than any single day.

### Privacy and data retention

The live database keeps data for a rolling 30-day window. Daily subscriber snapshots follow the same rule in the live database. The Privacy Policy has been updated to say this plainly. As before, the data is public YouTube statistics only, and nothing is collected about visitors.

## Five new groups

Over the past month, five groups were added to the dashboard:

- **Styxmata**
- **District#7**
- **ANXiA**
- **KIRA IDOL PROJECT**
- **YUNOME**

Their channels are now being tracked, and their pages are live alongside the existing organisations. Welcome to the dashboard.

## What's coming next

### More organisations, and a bigger main dashboard

The roster keeps growing, and more organisations are planned. The most notable change is the migration of **Nihil Action** and **Wakukira** members. They currently live on the indie dashboard and will be moved to the main dashboard, where they will get the same pages and the same subscriber growth tracking as everyone else.

### A year-and-month list on channel pages

With a new year about to begin, the channel page's stream history needs to scale. Today it is a single expanding list grouped by month. That works within one year, but it gets long once streams span several. We are changing it to a **multi-level expanding list: year first, then month**. Open a year to see its months, then open a month to see its streams. This will be a small UI update, timed to land before the calendar turns.

## Thank you

The tracker is a non-commercial fan project, and it grows because people use it and tell us what they want to see. If there is a group you'd like added or a feature you'd like to see, get in touch through the contact details in our Privacy Policy.

See you in the new year.
