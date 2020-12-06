MY used infrastructure is not really complicated, but mostly all new technologies for me.

![Overview over the architecture and workflow](./workflow.png "Architectural Overview")

Hosting:
- Netlify for the React Frontend
- Heroku for my PostgreSQL 
- Hasura for the GraphQL Client

Webtechnologies:
- ReactJS -> all done with Functional Components
- Grommet as Component Library
- TypeScript, JSON, Sass

I decided to go with Netlify as hoster, since I made already good experiences while hosting my blog there. Also Netlify is really big on the JAMstack thing, so perfect to hop on the train and use a service provider who is breathing those technologies.

While thinking about persisting the data, I thought about either going with a local noSQL, a hoested noSQL (Firebase livedatabase) or try something which I wanted to do a long time: GraphQL. But to not overcomplicate things (a full blown Apollo Client is overkill imo) I decided to go With Hasura and Heroku. Heard about that combination multiple times in talks and wanted to give it a try.

For the Frontend Stack there was no real discussion, at least that I want and have to use ReactJS. Since I wanted to go all-in, I also decided to use as React Component Library. Material UI and Bootstrap both have their respective Component Framework, but I wanted to go with something a bit smaller, so I decided after a short PoC to use Grommet