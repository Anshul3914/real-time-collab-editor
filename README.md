# Live Editor with React, Quill, and Socket.IO

This project is a collaborative text editor built using React, Quill, and Socket.IO. It allows multiple users to simultaneously edit a document in real-time, with changes instantly reflected across all connected clients. The frontend is developed using Vite with React, providing a fast and efficient development environment.

## Demo

#### Spinning up containers

<image src="https://raw.githubusercontent.com/Anshul3914/real-time-collab-editor/master/demo/images/spinning-up-containers.gif" width="667" height="223" />

#### Testing on local
They share the same URL, but modifications occur exclusively on one of them.

<image src="https://raw.githubusercontent.com/Anshul3914/real-time-collab-editor/master/demo/images/live-editor-run.gif" width="950" height="450" />

#### Cleanup

<image src="https://raw.githubusercontent.com/Anshul3914/real-time-collab-editor/master/demo/images/destroying-containers.gif" width="667" height="223" />

## Table of Contents

- [Live Editor with React, Quill, and Socket.IO](#live-editor-with-react-quill-and-socketio)
  - [Demo](#demo)
      - [Spinning up containers](#spinning-up-containers)
      - [Testing on local](#testing-on-local)
      - [Cleanup](#cleanup)
  - [Table of Contents](#table-of-contents)
  - [Features](#features)
  - [Getting Started](#getting-started)
    - [Prerequisites](#prerequisites)
    - [Usage Guidelines](#usage-guidelines)
  - [Contributing](#contributing)
    - [Prerequisites](#prerequisites-1)
    - [Environment Variables](#environment-variables)
    - [Running development server](#running-development-server)

## Features
- **Real-time Collaboration**: Multiple users can collaborate and edit the same document in real-time.
- **Rich Text Editing**: The Quill editor allows for easy and intuitive rich text editing.
- **Efficient Development**: The frontend is built with Vite and React, providing a fast and efficient development environment.
- **Socket.IO Integration**: Socket.IO is used for handling real-time communication between clients.

## Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js (v20.9.0+): [Download and install Node.js](https://nodejs.org/) [ONLY FOR DEVELOPMENT]
- Docker: [Download and install Docker](https://docs.docker.com/get-docker/)
- Docker Compose: [Download and install Docker Compose](https://docs.docker.com/compose/install/)

### Usage Guidelines
1. Clone the repository:

   ```bash
   git clone https://github.com/Anshul3914/real-time-collab-editor
   ```
2. To start the containers, ensure you are at the project's root directory and execute the following command:
    ```bash
    docker compose -f docker-compose.dev.yaml up
    ```
    You can append `-d` flag to run the containers in `detached mode`.
     ```bash
    docker compose -f docker-compose.dev.yaml up -d
    ```

3. Once you see serving message, follow the link to get started.
4. To halt the containers, terminate the process in the terminal using `Ctrl+C`. To remove the containers, ensure you are at the project's root directory and execute the following command:
    ```bash
    docker compose -f docker-compose.dev.yaml down
    ```
5. Ensure you clear all Docker images and rebuild them, along with the containers, in case there are code changes. To remove existing images, use the following commands:
    ```bash
    docker image remove real-time-collab-editor-client
    docker image remove real-time-collab-editor-server
    ```

## Contributing

We welcome contributions to enhance and improve this project! Follow the steps below to get started:

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/)
- [pnpm](https://pnpm.io/)

### Environment Variables
Create a .env file in root directory and add the following variables:

```.env
PROJ_SERVER_PORT=8001
PROJ_CLIENT_PORT=5173
PROJ_DEPLOYED_SERVER_URL=http://localhost:${PROJ_SERVER_PORT}
PROJ_DB_CONNECTION_STRING=mongodb://localhost:27017/editor-db
PROJ_DEPLOYED_FRONTEND_URL=http://localhost:${PROJ_CLIENT_PORT}
```

## Reproducible builds (pnpm lockfiles)
To avoid `ERR_PNPM_LOCKFILE_BREAKING_CHANGE` during Docker builds, regenerate lockfiles using the same pnpm version used by the Docker image (example: `10.16.1`):

```bash
# Ensure exact pnpm version
corepack prepare pnpm@10.16.1 --activate

# Regenerate lockfiles
cd server
pnpm install --lockfile-only
cd ../client
pnpm install --lockfile-only

# Commit files
git add server/pnpm-lock.yaml client/pnpm-lock.yaml
git commit -m "Regenerate pnpm-lock.yaml for pnpm@10.16.1"
```

After that you can safely restore `--frozen-lockfile` in Dockerfiles for deterministic builds.

---

## Troubleshooting

**Common problems**
- `ERR_PNPM_LOCKFILE_BREAKING_CHANGE` — regenerate lockfiles (see section above).
- Socket not connecting — check browser DevTools WebSocket tab; ensure `io()` target is `http://localhost:8001`.
- Different document UUIDs — make sure both tabs open the exact same URL path (same UUID).

**Useful commands**
```bash
docker ps
docker compose -f docker-compose.dev.yaml logs -f real-time-collab-editor-server
docker exec -it real-time-collab-editor-server sh
docker compose -f docker-compose.dev.yaml down --rmi all --volumes
```

**Manual socket test (browser console)**
```js
const s = io('http://localhost:8001');
s.on('connect', () => console.log('connected', s.id));
s.emit('edit', {test: 'hello'});
```

---

## Contributing
Pull requests are welcome. Please:
1. Fork the repo
2. Create a feature branch
3. Add tests & documentation
4. Open a PR with a clear description

---

## License
MIT © 2025 Your Name


