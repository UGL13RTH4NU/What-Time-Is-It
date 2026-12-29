# What Time Is It? — User Guide

[**Open the time zone converter**](https://ugl13rth4nu.github.io/What-Time-Is-It/) · [Back to the README](./README.md)

## Jump to a topic

- [Set or change your home time zone](#set-or-change-your-home-time-zone)
- [Convert an appointment to your time](#convert-an-appointment-to-your-time)
- [Check the current time elsewhere](#check-the-current-time-elsewhere)
- [Plan a game or group event](#plan-a-game-or-group-event)
- [Add or remove cities](#add-or-remove-cities)
- [Use the UTC cheat sheet](#use-the-utc-cheat-sheet)
- [Copy times or share an event link](#copy-times-or-share-an-event-link)
- [Change the clock format or theme](#change-the-clock-format-or-theme)
- [Troubleshoot unexpected results](#troubleshoot-unexpected-results)

## Set or change your home time zone

**Select the house icon and zone name at the top of the page**, beside the **12h** and **24h** buttons. On a phone, you may see just the house and the zone name.

1. In **Set home time zone**, select **Use device zone** if the suggested zone is correct. Otherwise, search for a city, country or time zone.
2. If you searched, select the matching result. For example, choose **Eastern Time · New York** for Virginia.
3. Check the first row under **Converted times**. The **Home** label marks your local time.

The app starts in US Eastern Time on a regular first visit. It remembers your choice in this browser when storage is available.

| Control | What it does |
| --- | --- |
| House and zone name at the top | Changes your saved home zone. |
| **Home** below the date and time | Tells the app that the time you entered is already in your home zone. |
| **From time zone** | Identifies the zone used by the appointment, meeting or game clock. |

[Back to topics](#jump-to-a-topic)

## Convert an appointment to your time

1. Look for the time zone on the invitation. If it already shows your local time, choose **Home**.
2. Otherwise, select **Mountain**, **Central** or **Pacific**, or open **From time zone** to search for another location.
3. Enter the **Date** and **Time** exactly as shown on the invitation. The results update automatically.
4. Read the **Home** row. Check both the time and the date.

**Example.** A January 12, 2027 appointment listed for 3:00 PM Mountain Time in Denver appears as **5:00 PM Eastern**. If the invitation says 3:00 PM Central Time in Chicago, it appears as **4:00 PM Eastern**.

Changing **From time zone** keeps the numbers you entered and changes what they mean. To see the same appointment in another city, use **Add city**.

[Back to topics](#jump-to-a-topic)

## Check the current time elsewhere

1. Select **Now** next to the time field.
2. Read the city you want under **Converted times**. Select **Add city** if it is missing.

**Now** takes a snapshot. Select it again to refresh the time. It replaces any appointment date and time you entered.

[Back to topics](#jump-to-a-topic)

## Plan a game or group event

1. Choose the clock you are starting from.

   - For an event you are planning in your own time, select **Home** below the fields.
   - For an announcement in UTC, select **UTC**.
   - For a server that always runs at a fixed offset, open **From time zone**, search for an offset such as `UTC+8`, and choose the result labeled **Fixed offset**.

2. Enter the event date and time using that clock.
3. Select **Add city** for each location you want to compare.
4. Check the dates before you share. **Next day** and **Previous day** are relative to the date entered at the top.

**Example.** A game starting at 10:30 PM Eastern on Saturday, January 2, 2027 falls on Sunday for players in London and Tokyo.

| Location | Local date | Local time |
| --- | --- | --- |
| New York | Sat, Jan 2 | 10:30 PM |
| UTC | Sun, Jan 3 | 3:30 AM |
| London | Sun, Jan 3 | 3:30 AM |
| Tokyo | Sun, Jan 3 | 12:30 PM |
| Sydney | Sun, Jan 3 | 2:30 PM |

[Open this example in the converter](https://ugl13rth4nu.github.io/What-Time-Is-It/#at=2027-01-03T03:30:00.000Z) to see the event in your own home zone. Shared links use UTC as the starting clock, so the day labels are relative to the UTC date.

[Back to topics](#jump-to-a-topic)

## Add or remove cities

1. Select **Add city** beside **Converted times**.
2. Search by city, country or offset. If your town is missing, choose a city that follows the same local clock rules.
3. Select a result to add it. Repeat for each location. **Saved** means the location is already included.
4. To remove a saved city, select the **×** on its row.

Home and UTC stay visible. If you remove a city that is also the **From** zone, it stays on screen until you choose a different starting zone.

[Back to topics](#jump-to-a-topic)

## Use the UTC cheat sheet

UTC stands for **Coordinated Universal Time**. It stays the same throughout the year. A minus sign means a location is behind UTC. A plus sign means it is ahead.

For example, when it is **12:00 noon UTC**, a clock at **UTC−5** reads **7:00 AM**, and a clock at **UTC+5:30** reads **5:30 PM**.

1. Set your event date and time first.
2. Find **UTC cheat sheet** on the right. On smaller screens, scroll below the converted times.
3. Select **Browse all offsets** to see locations grouped by their offset at the event. Search for a country or enter an offset such as `UTC-5`.
4. Select **+ Add** beside a location to include it in your results.

Choose a city for local appointments. New York, for example, uses UTC−5 in winter and UTC−4 in summer. A fixed UTC−5 clock stays at that offset all year.

[Back to topics](#jump-to-a-topic)

## Copy times or share an event link

Check the event date and time, then use one of the buttons below **Converted times**.

| Select | What to do next |
| --- | --- |
| **Copy times** | Paste the schedule into chat, a text message or an email. UTC appears first, followed by the other displayed locations and dates. |
| **Share link** | Paste the link into your message. Each person who opens it sees the same event in their own saved home zone, with their own cities. |

On a first visit through a shared link, the app tries to use the recipient’s device zone. Check the **Home** row and change it at the top if necessary.

Anyone with the link can see the event date and time. If you change the event, copy and send a new link. The old link still points to the original time.

[Back to topics](#jump-to-a-topic)

## Change the clock format or theme

- Select **12h** for times such as **3:00 PM** or **24h** for **15:00**. This changes the results and copied schedule. The time entry field follows your device settings.
- Select the **moon** at the top to use dark mode or the **sun** to return to light mode.

[Back to topics](#jump-to-a-topic)

## Troubleshoot unexpected results

| What you see | What to check |
| --- | --- |
| The time is off by an hour | Check the event date, the **From time zone** and your **Home** row. If the invitation uses local time, choose a city that observes the same daylight saving rules. |
| The app says the time was skipped | The clocks moved forward over that time. Confirm the intended time with the organizer before entering a different one. |
| The app offers **First** and **Second** | The clocks moved back and the same time occurred twice. Choose the occurrence matching the organizer’s UTC offset. If you are unsure, ask for the UTC time. |
| The copy button opens a text box | Select and copy the text manually, then paste it into your message. |
| **Share link** is unavailable in a downloaded copy | Use [the online converter](https://ugl13rth4nu.github.io/What-Time-Is-It/) to create a link, or use **Copy times** to share the schedule as text. |
| Your cities or settings disappeared | Open the same browser and device you used before. Preferences are stored locally. Clearing site data or closing a private browsing session can remove them. |

[Back to topics](#jump-to-a-topic) · [Open the converter](https://ugl13rth4nu.github.io/What-Time-Is-It/)
