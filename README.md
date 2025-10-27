# Verdaccio Server

This is a private npm registry using Verdaccio, configured for deployment on Render.com.

## Local Testing

1. Install dependencies:
   ```
   npm install
   ```

2. Start the server:
   ```
   npm start
   ```

   This will run Verdaccio on port 4873 (or the PORT env var).

## Deployment to Render.com

1. Push your code to a GitHub repository.

2. Go to [Render.com](https://render.com) and create a new Web Service.

3. Connect your GitHub repo.

4. Set the following in the service settings:
   - **Runtime**: Node.js
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Environment Variables**: Add `PORT` with a value, e.g., 10000 (Render will set this automatically). Also, modify `listen` in config.yaml to `0.0.0.0:${PORT}` for Render.

5. Deploy.

The server will be accessible at the provided URL, e.g., https://your-app.render.com.

## Usage

- To publish packages: `npm publish --registry https://your-app.render.com`
- To install: Add the registry in your .npmrc or use `--registry`.

## Security

- The config allows access for all, but you can modify config.yaml for authentication.
- To add users: Use `verdaccio` CLI or edit htpasswd file.
