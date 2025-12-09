# Episode Queries

This directory contains GraphQL queries for fetching episode data from the Rick and Morty API.

## Files

- `episode-page-1.graphql` - Query for episode with ID 1
- `episode-page-1-output.json` - Output for episode ID 1
- `episode-page-2.graphql` - Query for episode with ID 2
- `episode-page-2-output.json` - Output for episode ID 2
- `episode-page-3.graphql` - Query for episode with ID 3
- `episode-page-3-output.json` - Output for episode ID 3
- `episode-page-4.graphql` - Query for episode with ID 4
- `episode-page-4-output.json` - Output for episode ID 4

## GraphQL Endpoint

All queries are executed against: `https://rickandmortyapi.com/graphql`

## Note

The queries use `episode(id: ID!)` to fetch specific episodes by their ID, despite the file naming convention using "page".

