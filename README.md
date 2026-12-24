# OpenBridge

**Find the help around you. Share what you know.**

OpenBridge is an open-source, mobile-first directory concept for finding essential local services: health care, food, shelter, education, work, and legal support. It is designed to be understandable, lightweight, and usable in more than one language.

## Why this problem

Access to essential services is a basic need, but the information people need is often scattered across organizations, hard to search, or unavailable in a familiar language. OpenBridge explores a community-maintained, low-bandwidth way to make that information easier to find.

Useful background:

- [WHO: Universal health coverage](https://www.who.int/news-room/fact-sheets/detail/universal-health-coverage-%28uhc%29)
- [ITU: Facts and Figures 2024](https://www.itu.int/itu-d/reports/statistics/facts-figures-2024/)

These sources describe important parts of the access and connectivity problem; they do not establish that this prototype solves it. The product direction should be validated with local communities before being deployed.

## Try the prototype

Open `index.html` in a modern browser, or serve this folder with any static web server. There is no build step, account, tracker, or third-party runtime dependency.

The prototype includes:

- Search and category filters for essential services.
- English and Vietnamese interface text.
- A form for adding a service and exporting listings as JSON.
- Illustrative sample listings, clearly labeled as examples.
- Browser-local storage so saved listings stay on the device.
- A cached app shell for low-connectivity use after the first visit (requires HTTPS or localhost).

## Important limitations

- This is a front-end prototype, not a live directory. Listings are stored only in the current browser and are not shared with other people.
- Sample entries are fictional and must not be relied on for real-world help.
- Listings are not independently verified. OpenBridge is not an emergency service; contact local emergency services directly when there is immediate danger.
- Do not enter private or sensitive personal information.

## Run locally

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Where to go next

Work with local organizations and residents to choose one launch community, establish verification and moderation, agree on safe data practices, and test whether people can find relevant help quickly. A shared, trusted directory requires a backend and local partners; adding more countries or sample records alone will not create one.

## Contributing

Issues and pull requests are welcome. Please keep accessibility, low-bandwidth use, clear sourcing, and the safety of people seeking help in mind.
