# Local installation guide

So that the two components can be tested mutually and developed together, they can be connected to each other. The following instructions help with the linking during development.

Recommended IDE: Visual Studio Code (VSC)
- Required Extensions:
  - Docker
  - Java Extension Pack
  - JavaScript and TypeScript Nightly
  - Lombok Annotations Support for VS Code

The following must also be installed for development:
- [Docker for Windows](https://www.docker.com/products/docker-desktop)
- [JDK 21](https://jdk.java.net/archive/)
- [Node.js](https://nodejs.org/en/)
- [Maven](https://maven.apache.org/download.cgi)


## datacat API:
1. Clone the project [datacat](https://github.com/dd-bim/datacat) into a local folder
2. Install dependencies
```shell
$ mvn clean install
```
3. If necessary, restart the project (`Ctrl`+ `Shift` + `P`: _Java: Clean Java Language Server Workspace_)
4. Create Docker images and containers
```shell
$ docker-compose up -d
```

**Possible problems when setting up the project:**
- mvn not found -> Maven not installed
- Download of images fails -> possibly configure proxy in Docker (see [Docker Docs](https://docs.docker.com/network/proxy/#configure-the-docker-client))


## datacat editor
1. Clone the project [datacat-editor](https://github.com/dd-bim/datacat-editor) into a local folder
2. Install dependencies
```shell
$ npm install
```
3. In the .env file, the variable `VITE_API_URL=http://localhost:8080/graphql` is adjusted as needed. This controls the connection to the API via port 8080

4. Start the editor
```shell
$ npm start
```

The login is now functional through the connection to the API, so you can access all pages of the editor (login data see `docker-compose.yml` of the API). The editor can now be modified during runtime. By saving the changes, the editor is updated in the browser.

**Possible problems when setting up the project:**
- npm not found -> Node.js not installed
- Firefox sometimes does not display all elements of the interface -> Recommendation: Use Chrome or Edge for development
