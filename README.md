
# Merged SmartLight Project (backend + frontend)

Structure created:
- server/    -> backend (original Website_-master)
- client/    -> frontend React app (original SmartLight-master)
- package.json -> root scripts for running both parts (uses concurrently)

## How to run (development with hot reload)
1. Make sure Node.js is installed on your machine.
2. Open a terminal at the project root (`merged_smartlight_project`).
3. Install dev dependency (concurrently):
   ```bash
   npm install
   # or only install concurrently globally: npm install -g concurrently
   ```
4. Install backend and frontend dependencies (from project root):
   ```bash
   npm install --prefix server
   npm install --prefix client
   ```
5. Start both server and client together:
   ```bash
   npm run dev
   ```
   - server will run at the port defined in `server/server.js` (default 5000).
   - client will run with `react-scripts start` (default port in client package.json).

## How to run as a single app (build frontend and serve from backend)
1. Build the frontend:
   ```bash
   npm run build --prefix client
   ```
2. Copy `client/build` contents into `server/public` (backup the old `server/public` first if needed).
3. Start the backend (which serves static files from `server/public`):
   ```bash
   npm start --prefix server
   ```

## Notes
- I skipped copying `node_modules` to keep the archive small. Run `npm install` in both `server` and `client` before starting.
- If you want I can prepare the `client/build` now, but that requires running `npm run build` which cannot be executed in this environment. You should run it locally after installing Node.js and dependencies.


IMPORTANT:
- I changed the client `start` script to use the default port 3000 (removed `PORT=5000`) to avoid port conflict with the backend (which listens on 5000).
- During development, run the client on port 3000 and the server on port 5000.
