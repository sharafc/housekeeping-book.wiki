My used infrastructure is not really complicated, but mostly all new technologies for me.

![Overview over the architecture and workflow](./workflow.png "Architectural Overview")

Hosting:
- [Netlify](https://www.netlify.com/) for the React frontend
- [Heroku](https://wwww.heroku.com/) for my PostgreSQL
- [Hasura](https://www.hasura.io) for the GraphQL client

Webtechnologies:
- [ReactJS](https://reactjs.org/) &rarr; all done with functional components
- [Grommet](https://v2.grommet.io) as component library
- [TypeScript](https://www.typescriptlang.org/), [JSON](https://www.json.org), [Sass](https://sass-lang.com/)

I decided to go with Netlify as hoster, since I made already good experiences while hosting my blog there. Also Netlify is really big on the [JAMstack](https://jamstack.org/) thing, so perfect to hop on the train and use a service provider who is breathing those technologies.

While thinking about persisting the data, I thought about either going with a local NoSQL, a hosted NoSQL ([Firebase Realtime Database](https://firebase.google.com/products/realtime-database)) or try something which I wanted to do a long time: [GraphQL](https://graphql.org/). But to not overcomplicate things (a full blown Apollo client is overkill in my opinion) I decided to go with Hasura and Heroku. Heard about that combination multiple times in talks and wanted to give it a try.

For the frontend stack there was no real discussion, at least that I want and have to use ReactJS. Since I wanted to go all-in, I also decided to use as React component library. [Material UI](https://material-ui.com) and [Bootstrap](https://react-bootstrap.github.io/) both have their respective component framework, but I wanted to go with something a bit smaller, so I decided after a short PoC to use Grommet.
