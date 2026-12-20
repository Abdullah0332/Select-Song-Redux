# Select-Song-Redux

A small React and Redux example that shows a list of songs and the details of the one that is selected.

## Features

- List of four songs held in the Redux store
- "Select" button that dispatches a `SONG_SELECTED` action
- Detail panel for the selected song, with a prompt when nothing is selected

## Built with

- React (Create React App)
- Redux and React Redux
- Semantic UI, loaded from a CDN in `public/index.html`

## Project structure

- `src/actions/index.js`: action creator
- `src/reducers/index.js`: song list and selected song reducers
- `src/components/SongsList.js`: song list
- `src/components/SongDetail.js`: detail panel
- `src/index.js`: creates the store and renders the app

## Getting started

```bash
npm install
npm start
```

The development server runs on http://localhost:3000.

## Status and limitations

- Learning project from 2020. It uses older library versions, and its version of `react-scripts` predates Node.js 17, so an older Node.js release may be needed.
- The song list is hardcoded in the reducer and no audio is played.
- The "Duration" line in the detail panel currently shows the song title instead of the duration.
