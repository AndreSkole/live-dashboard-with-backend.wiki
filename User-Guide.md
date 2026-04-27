# User Guide

This page explains how a regular user can use the Live Sports Dashboard.

## What the Site Is For

The dashboard is made to help users quickly view:

- football matches
- Formula 1 races
- live, finished and upcoming events
- search results across the supported sports

The goal is to make sports data easy to read from one place.

## Main Pages

### Home
<img width="2004" height="1349" alt="Screenshot_20260427_082746" src="https://github.com/user-attachments/assets/cbcae107-bf68-4615-bf49-33aa7fb75fe5" />

The home page gives a combined overview of football and Formula 1.

From here, the user can:

- choose a sport
- change how many cards are shown
- search by team, race, driver or league
- switch between today's events and all events

### Football

The football page focuses only on football matches.

The user can:

- search for teams or matches
- see today's matches
- view earlier and upcoming matches
- open the match details page

### Formula 1
<img width="2116" height="1356" alt="Screenshot_20260427_082820" src="https://github.com/user-attachments/assets/5e9fa2a7-65bc-42fd-a5bc-1a5c8cda52b5" />

The Formula 1 page focuses only on F1 races.

The user can:

- search for races, locations or teams
- see today's races
- view earlier and upcoming races
- open the race details page
<img width="2099" height="1364" alt="Screenshot_20260427_082903" src="https://github.com/user-attachments/assets/7ea7d7b8-c355-4f31-bba0-bb424d9675c9" />

### Search
<img width="2099" height="1364" alt="Screenshot_20260427_082940" src="https://github.com/user-attachments/assets/b8b927bd-4360-4242-ae8d-eb35711c9a3b" />

The search page lets the user search across all supported sports.

The user can type at least two characters to search for:

- football teams
- leagues
- F1 races
- drivers
- teams

## How to Use the Site

## 1. Open the dashboard

Open the website in a browser.

## 2. Choose a page

Use the top navigation to go to:

- Home
- Football
- Formula 1
- Search

## 3. Search for content

Type into the search field.

Notes:

- the search starts when at least 2 characters are entered
- short inputs are ignored to avoid poor results
- results update based on the entered text

## 4. Filter what is shown

Depending on the page, the user can:

- show only today's events
- show all events
- change the number of visible cards

## 5. Open event details

Users can click a card to open more details for a football match or F1 race.

## Event Status

The dashboard uses simple status labels:

- `Kommende` for upcoming events
- `Direkte` for live events
- `Ferdig` for finished events

These labels help users understand the current state of an event quickly.

## Mobile and Responsive Use

The site is built to work on:

- desktop
- tablet
- mobile

The layout adjusts to different screen sizes so users can still:

- read the cards clearly
- use the navigation
- search without layout problems

## If Something Does Not Work

If the user does not see data, common reasons are:

- the backend is not running
- the latest sync has not completed yet
- the API source is temporarily unavailable

In that case, an admin or developer should check:

- `/api/health`
- `/api/sync-status`
- backend logs

## Summary

The Live Sports Dashboard is meant to be simple and fast for users. The main actions are to browse events, search across sports, and open details for specific matches or races.
