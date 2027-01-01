# SCREEN TIME / IMDb Wrapped

**[Open IMDb Wrapped](https://puppycod.github.io/imdb-wrapped/)**

A static, English-language year-in-review page for IMDb ratings CSV exports. It runs in the browser and is ready for GitHub Pages.

## Use locally

Open `index.html` in a modern browser, export your IMDb ratings, then choose the CSV file. The file is parsed locally and is not uploaded or saved by the site.

## What the recap uses

- `Date Rated` to populate available rating years and select the recap year
- `Your Rating` and `IMDb Rating` for the two averages and the biggest rating difference
- `Title`, `Original Title`, `URL`, and `Title Type` for title lists and movie/series filters
- `Genres` and `Directors` for most-rated lists
- `Runtime (mins)` for total runtime
- `Year` for release-decade counts
- `Num Votes` for the audience-favorite title list
- `Release Date` is shown beside titles, and `Const` is used as a fallback for IMDb title links

IMDb's ratings export contains rating dates, not confirmed watch dates, so the selected year is a rating-year recap. A profile link only opens IMDb; the page cannot read ratings directly from an IMDb profile.

## Share your recap

Select **Share / Export** at the bottom of the recap. The full-year PNG includes the same headline metrics and chart summaries as the page, plus the top five personal ratings and top five IMDb-vote titles. The page shows top ten for each title list. Choose **Download Image** to save a PNG, or **Copy Image** to put it on the clipboard (browser support required).

## Publish with GitHub Pages

1. Put `index.html` at the repository root (or use this folder as the repository).
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.

The site will be available at `https://<username>.github.io/<repository>/` after GitHub finishes deploying.

This is an independent fan project and is not affiliated with IMDb.

## License

IMDb Wrapped is licensed under the [MIT License](LICENSE).
