## Getting started

1. Prerequisites
  - Node.js 14+
  - npm (bundled with Node.js)
  - Docker Desktop

2. Install dependencies

  ```powershell
  npm install
  ```

3. Run the server

  ```powershell
  npm run server
  # or
  node .\server\index.js
  ```

  - When the server finishes loading it will log a message such as:

  ```
  Game server running at http://localhost:[PORT]
  ```


4. Visit the client
  - Open your browser and point to the port specified, for example:

  ```
  http://localhost:[PORT]
  ```


## Troubleshooting

  - Configure the port via an environment variable or a `.env` file

  - Create a `.env` file in the project root with a `PORT` value (an example `.env` is included):

  ```text
  PORT=3000
  ```

  - The server will read `PORT` from the environment, so you can also start the server with an inline environment variable (PowerShell example):

  ```powershell
  $env:PORT=3000; npm run server
  # or
  $env:PORT=3000; node .\server\index.js
  ```

- "Missing dependencies": run `npm install` and ensure there are no install errors.
