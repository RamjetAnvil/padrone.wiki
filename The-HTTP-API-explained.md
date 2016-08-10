# Introduction

Padrone is a HTTP web server that tracks running hosts and the clients that are playing on those hosts. It handles authentication of Itch.io, Steam, and Oculus. To make use of Padrone for your own game you have to setup your own Padrone server and learn how to communicate with it from your game. This article will explain how to use the Padrone HTTP Api.

# Authentication

Each request in Padrone has to be authorized, which means that to host or join a game you have to have a valid Steam, Itch.io, or Oculus account and own the game on that specific platform. To add these credentials to a request Padrone requires you to add a `X-Padrone-Auth` header to the request with the following data:

- `steam:` A hex string of the Steam auth ticket obtained through the Steam API in your game.
- `itch.apikey:` an API key obtained from the `ITCHIO_API_KEY` environment variable. See: https://itch.io/docs/itch/integrating/manifest.html for further details
- `itch.downloadkey:` a user's download key
- `oculus:` a user id then `,` and then a nonce obtained by the Oculus API

All Auth header strings should be base64 encoded.

An example auth header looks like this:
`oculus:1013516932049277,h23OtmpjntSs1rIczq4ovFdWd57xWARXxLyXGtSSBk15vthjfacZRHFs6VIQIQVZ`

Once authenticated Padrone caches the result of the authentication such that it does not have to make a third-party API for each request. It's a good idea **not** to renew an auth ticket/nonce for each request because otherwise Padrone can't cache anything.

# The API

## Registering a host
Registers a host under the account provided in the auth header. If there is already a host registered with this account it will unregister that first before registering a new one.

*Endpoint:*
```
app/register-host
```

*Input (JSON):*
``` 
{hostName: string, 
 peerInfo: {internal: "127.0.0.1:8000", external: "127.0.0.1:8000"},
 password: null or string,
 isPrivate: boolean,
 version: string,
 maxPlayers: int}
```

*Output:*
```
StatusCode: OK or StatusCode: NotAcceptable
```

## Unregistering a host
Unregisters a host

*Endpoint:*
```
app/unregister-host
```

*Input (JSON):*
```
{internal: "127.0.0.1:8000", external: "127.0.0.1:8000"}
```

*Output:*
```
StatusCode: OK
```

## Pinging the host

Pings a host to indicate that it's still up and running. Also provides data on which clients are connected to this host such that Padrone can unregister the clients from this host if they're not there.

*Endpoint:*
```
app/ping
```

*Input (JSON):*
```
{hostEndpoint: "127.0.0.1:8000",
 connectedClients: ["58de3852-30ce-4150-840a-ed30809418af", ...]}
```

*Output:*
```
StatusCode: OK or StatusCode: NotAcceptable
```

## Joining a host

Allows clients to join a host and provides them with a `sessionId` and a `secret` to communicate with the host.

*Endpoint:*
```
app/join
```

