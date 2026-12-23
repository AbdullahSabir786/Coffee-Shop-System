# Coffee-Shop-System

Installation and use

You need Node.js and npm. Run npm install to install the dependencies, then npm run dev to start the development server, and open http://localhost:3000. On Windows, run these commands from Git Bash or WSL because the development script uses rm -rf. For production, run npm run build followed by npm start.

Configuration

Create a file named .env.local in the project root. Set GEMINI_API_KEY for the AI barista, JWT_SECRET to a long random string for signing login tokens, and APP_URL to the address where the app is hosted.

Project organisation

Pages and API routes are in src/app, interface components in src/components, authentication, caching and server state in src/lib, and the default menu in src/data. The older server.ts file and WEBSITE_REPORT.md describe an Express and Vite setup, while the current npm scripts run Next.js.
