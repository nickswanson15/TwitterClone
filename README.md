# Building a social feed with React and Express

A full-stack project exploring how a follow graph changes what people see in a feed. Users can sign up, publish short posts, follow accounts, reply, like and repost. React renders the interface, Express handles requests, and Mongoose stores users and posts in MongoDB.

## Follow a request through the application

1. [App.js](client/twitter/src/App.js) maps `/feed` to the [feed component](client/twitter/src/components/feed.js). The component requests `GET /feed`.
2. The [Express server](server/index.js) checks the session with Passport, loads the current user’s following list and queries the Tweet collection.
3. The query combines the user’s own top-level posts, top-level posts from followed accounts, posts the user reposted and posts reposted by accounts they follow.
4. The server includes the authors in the result and returns the user and tweets to React.

For example, if Alex follows Sam and Sam reposts a post by Jo, Alex can see Jo’s post even without following Jo. Removing the repost removes that reason for the post to appear.

## Code map

| Feature | Client | Server routes |
| --- | --- | --- |
| Accounts | [Sign up](client/twitter/src/components/signup.js) and [log in](client/twitter/src/components/login.js) | `POST /signup`, `POST /login` |
| Conversations | [Post detail](client/twitter/src/components/tweet.js) | `GET /tweet/:id`, `POST /reply`, `POST /like` |
| Social graph | [Connections](client/twitter/src/components/connections.js) | `GET /connections/:id`, `POST /follow` |
| Discovery | [Explore](client/twitter/src/components/explore.js) | `GET /explore`, `POST /search` |
| Checkout prototype | [Subscription screen](client/twitter/src/components/twitterblue.js) | `POST /create-payment-intent` |

## Local development notes

Start with `node --check server/index.js` from the repository root. This validates server syntax without connecting to any services.

The [client](client/twitter/package.json) and [server](server/package.json) have separate dependency manifests. Before starting them, review these assumptions in the original project.

- The React development proxy and the server’s allowed origin refer to the historical deployment. Point them to the local API and local React origin respectively. The [checkout form](client/twitter/src/components/checkoutform.jsx) also contains a deployment-specific return URL.
- The server reads `MONGO_URI`, `STRIPE` and an optional `PORT` (default 8000). It loads `./config/config.env` relative to the server working directory. Use a disposable database, test-mode credentials and synthetic accounts. Keep local values out of Git.
- Once configured, install dependencies separately in `client/twitter` and `server`. Run `npm run dev` from `server` to start both processes.

This is a learning project. Keep it isolated from real customer information and live payments.

[Nick Swanson](https://nickswanson15.github.io/) · [GitHub profile](https://github.com/nickswanson15)
