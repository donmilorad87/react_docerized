# React Dockerized

A Create React App project wrapped in a complete Docker workflow: a development container with hot reload, a separate container for running the tests, a multi-stage production image served by Nginx, and a Travis CI pipeline that runs the tests in Docker and deploys to AWS Elastic Beanstalk.

## Features

- **Development container** (`Dockerfile.dev`, `node:21-alpine`) running the CRA dev server with the source mounted as a volume, so changes reload live.
- **Test container** - a second Compose service that runs `npm run test` against the same mounted source.
- **Production image** (`Dockerfile`) - multi-stage build: `node:16-alpine` builds the app, then the static files are copied into an `nginx` image on port 80.
- **CI/CD** (`.travis.yml`) - builds the dev image, runs the tests with `CI=true`, and on the `master` branch deploys to AWS Elastic Beanstalk. AWS credentials come from the `AWS_ACCESS_KEY` and `AWS_SECRET_KEY` environment variables in Travis.

## Tech stack

- React 18 (Create React App, `react-scripts` 5)
- Jest + React Testing Library
- Docker, Docker Compose, Nginx
- Travis CI, AWS Elastic Beanstalk

## Getting started

### Development with Docker

```bash
docker compose -f docker-compose-dev.yml up --build
```

- App: <http://localhost:3000>
- The `tests` service runs the test suite in watch mode alongside it.

### Production image

```bash
docker compose up --build
```

The built app is served by Nginx at <http://localhost>.

### Without Docker

```bash
npm install
npm start          # dev server on http://localhost:3000
npm test           # test runner in watch mode
npm run build      # production build into build/
```

## Project structure

```
.
├── Dockerfile               # production: build with Node, serve with Nginx
├── Dockerfile.dev           # development / test image
├── docker-compose.yml       # production service (port 80)
├── docker-compose-dev.yml   # web (port 3000) + tests services
├── .travis.yml              # CI: test in Docker, deploy to Elastic Beanstalk
├── public/
└── src/                     # React app and tests
```

## License

See [LICENSE](LICENSE).
