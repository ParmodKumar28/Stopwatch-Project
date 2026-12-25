# Super Hero Hunter

A superhero search app built with plain JavaScript and the Marvel API. Search for heroes, read their details and save your favourites.

**Video demo:** https://youtu.be/n-gV5pB14bE

![Super Hero Hunter home page](docs/screenshots/home.png)

## Features

- Browse superheroes on the home page
- Search by name, with results that update as you type
- Details page with bio, comics, events and stories
- Add and remove favourites, saved in your browser

## Screenshots

*The heroes shown here are made-up sample data.*

**Hero details**

![Hero details page](docs/screenshots/details.png)

**Favourites**

![Favourites page](docs/screenshots/favourites.png)

## Tech Stack

| Part | Technology |
| --- | --- |
| Frontend | HTML, CSS, JavaScript |
| Styling | Bootstrap 5, Font Awesome |
| Data | Marvel API |
| Saved favourites | `localStorage` |

## Getting Started

```bash
git clone https://github.com/ParmodKumar28/Super-Hero-Hunter.git
cd Super-Hero-Hunter
```

Open `index.html` in your browser. There is nothing to install.

## Project Structure

```
Super-Hero-Hunter/
├── index.html        # Home page and search
├── character.html    # Hero details
├── favourites.html   # Saved favourites
├── script.js         # API calls, search and favourites
└── style.css
```

## Good to Know

Marvel closed its public API in late 2025, so the app no longer loads heroes. The code and the video show how it worked. This is a learning project and is not connected to Marvel.

## Author

**Parmod Kumar** – [@ParmodKumar28](https://github.com/ParmodKumar28)
