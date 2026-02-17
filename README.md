Project Overview
A small Movie Search app that queries OMDb using fetch + async/await. Users can type a movie title, filter by type (movie/series/episode), optionally add a year, view results with posters, and paginate through results. Demonstrates API integration, async/await, DOM updates, and basic UX (loading, no-results, errors).

Key Features
Search by title (debounced input) using OMDb s= search endpoint.
Filter by type (type=movie|series|episode) and year (y=).
Display poster, title, year, and type; fallback image for missing posters.
Pagination support (OMDb returns max 10 results per page; uses page=).
Loading indicator, friendly error / empty-state messages.
Clear instructions to insert your OMDb API key.
