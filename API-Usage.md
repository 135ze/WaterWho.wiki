## Syntax for calling api endpoints:

There are two types of endpoints we are mainly using. Queries and Mutations:

-------------------------------------------------------------------------------------------

Queries retrieve data:

Syntax:
`const val = api.route.endpointName.useQuery().data`

example:
`const val = api.post.getMany.useQuery().data`

-------------------------------------------------------------------------------------------

Mutations allow you to edit and create data in database:

Syntax:

`const func = api.router.endpointName.useMutation().mutate;`

`func({information required});`

example:

`const func = api.post.setElo.useMutation().mutate;`

`func({text: champsDB[player] ?? "", elo: newWinnerEloPlayer});`

-------------------------------------------------------------------------------------------

# APIs that can be called
(check server/routes for specific implementations)

## Route Profile:
upsertProfile:
- Updates a profile. If there's no profile it creates a new one.

getProfile:
- Retrieves a profile.

getMatches:
- Retrieves people who have accepted a user's application (and/or users who they have accepted)