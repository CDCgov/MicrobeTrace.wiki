[![MicrobeTrace](https://raw.githubusercontent.com/CDCgov/MicrobeTrace/master/img/android-chrome-192x192.png "MicrobeTrace")](https://microbetrace.cdc.gov/MicrobeTrace/)

# Deployment Guide

**Note: This information is intended for developers and system administrators.**

MicrobeTrace is now built with Angular. The application compiles to static files that can be served by any web server.

## Quick Start

1. **Clone the repository**

   ```bash
   git clone https://github.com/CDCgov/MicrobeTrace.git
   cd MicrobeTrace
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Build the application**

   ```bash
   npm run build -- --configuration production
   ```

   The compiled files will appear in `dist/MicrobeTrace/`.

4. **Serve the static files**

   Host the contents of `dist/MicrobeTrace` with your preferred web server (Nginx, Apache, S3, etc.). If you only need a quick local server you can use:

   ```bash
   npx http-server dist/MicrobeTrace
   ```

   Then browse to `http://localhost:8080/` (or the port shown in the output).

## GitHub Pages Deployment

MicrobeTrace can be published directly to GitHub Pages using the provided `deploy` script:

```bash
npm run deploy
```

This command builds the app and pushes the contents of `dist/MicrobeTrace` to the `gh-pages` branch of the repository.

## Building a WAR package

If you need to deploy to a Java application server such as Tomcat, you can create a WAR file using the scripts in the `scripts/` directory:

```bash
# Linux/macOS
./scripts/build-war.sh

# Windows
scripts\build-war.cmd
```

The resulting WAR file will be saved in the `dist/` directory.

## Local Development

For development and testing you can run the Angular dev server:

```bash
npm start
```

The application will be available at `http://localhost:4200/` and will reload as you make changes.
