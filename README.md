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

**Quick start:** on GitHub, choose **Code → Download ZIP**, extract the folder, then open `index.html` in a modern browser. No install, account, or build step is needed. Searching and adding listings run in the browser; saved listings are private to that browser on that device. Browser privacy settings may disable local storage.

For the optional offline app-shell cache, serve the folder from localhost instead (service workers do not work from a `file://` URL). Python 3 is sufficient:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>. There are no third-party runtime dependencies or trackers.

The prototype includes:

- Search and category filters for essential services.
- English and Vietnamese interface text.
- A form for adding a service and exporting listings as JSON.
- An empty directory until a person adds a listing; there are no fake sample services.
- Browser-local storage so saved listings stay on the device.
- A public-source URL and optional last-checked date on contributed listings.
- A cached app shell for low-connectivity use after the first visit over HTTPS or localhost.

## Important limitations

- This is a front-end prototype, not a live directory. Listings are stored only in the current browser and are not shared with other people.
- A link and date are supplied by the contributor and do **not** mean OpenBridge has independently checked a listing. Confirm details with the service before relying on them.
- OpenBridge is not an emergency service; contact local emergency services directly when there is immediate danger.
- Do not enter private or sensitive personal information.

## Where to go next

Work with local organizations and residents to choose one launch community, establish verification and moderation, agree on safe data practices, and test whether people can find relevant help quickly. A shared, trusted directory requires a backend and local partners; adding more countries or sample records alone will not create one.

## Contributing

Issues and pull requests are welcome. Please keep accessibility, low-bandwidth use, clear sourcing, and the safety of people seeking help in mind.
