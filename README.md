# What Time Is It?

A browser-based time zone converter for appointments and group events. Open `index.html` in a modern browser. The app has no build step, API key, external assets or user accounts.

## Convert an appointment

1. Select the house at the top to set your home zone. A regular first visit starts in US Eastern Time.
2. Choose the time zone printed on the invitation. The quick buttons include US Mountain (Denver) and US Central (Chicago).
3. Enter the **date and time on the invitation**. Changing the source keeps those numbers in place. Read the first row for your home time.

For example, 3 PM in Denver on January 12, 2027 is 5 PM in New York. Select **Now** to fill in the current time in the source zone. The form then stays at that time while you compare results.

## Plan a group event

- Select **Home** to start with your own clock, or **UTC** for a UTC server event. Use the source picker to search a fixed offset such as UTC+8 if the game runs on a fixed clock.
- Choose **Add city** and search for a country, representative city or UTC offset. Use **Browse all offsets** to explore places by their offset at the event. A country can appear in more than one group.
- **Previous day** and **Next day** compare each row with the date you entered. The sun and moon icons indicate approximate time of day, not sunrise or sunset.
- **Copy times** puts UTC first and includes each local date. Paste the result into game chat.
- On a hosted page, **Share link** copies the event instant in UTC. A visitor opening that link sees their saved home zone, or their browser's zone on a first visit if recognized. The link leaves their city list intact. A downloaded file still supports copying the schedule as text.

## Publish with GitHub Pages

1. Create a public repository, for example `what-time-is-it`. Upload the extracted files directly to the root of the `main` branch. The home page must be named `index.html` in lowercase.
2. Open **Settings → Pages → Build and deployment**.
3. For **Source**, select **Deploy from a branch**. Choose **main** and **/(root)**, then **Save**.
4. When deployment finishes, use **Visit site** and bookmark the resulting URL. Visitors can open the public page without a GitHub account.

See [GitHub Pages publishing sources](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Timekeeping and privacy

The converter uses the browser's built-in Intl time zone rules. Location names are based on the public-domain [IANA time zone database](https://www.iana.org/time-zones) zone.tab, release 2026f. This is a list of representative locations, not every city. Keep your browser and operating system updated for rule changes.

Named zones follow local changes. For example, Denver can be UTC−7 or UTC−6, while a fixed UTC−7 stays the same. If the clocks skip the entered time, conversion stops. When a time repeats, choose the first or second occurrence. The 12h/24h control formats results and copied text. Native date and time input controls follow device settings.

Preferences are stored in the current browser when available. Clearing site data removes them. Local-file storage behavior varies by browser. The app does not send appointments to a server or include analytics. The hosting provider can log visits. Anyone with an event link can read the date and time it contains.
