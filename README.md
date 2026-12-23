# Workout Timer

A configurable workout timer. Choose the workout type, number of sets, break duration, and set length, then track your progress through the session with a sound cue on each interval.

**Live:** https://wokout-timer.vercel.app/

## Stack
- React 18 (Create React App)
- Plain CSS, local component state (`useState`/`useEffect`) — no backend

## Getting Started
```bash
npm install
npm start
```
Open [http://localhost:3000](http://localhost:3000).

## Project Structure
```
src/
  App.js          # Workout config + timer state and controls
  Calculator.js   # Duration calculation from sets/breaks/config
  ClickSound.m4a  # Interval sound cue
```
