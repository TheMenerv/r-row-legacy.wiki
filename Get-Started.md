## Installation

1. Clone this repository
2. Open the file `/index.html`
3. Change the title between `<title>` tag
4. Open the file `/package.json`
5. Change all field that you want like `name`, `description`, `repository`, etc...
6. Replace `/favicon.ico` file with yours.
7. Edit `/src/config.json` file.

## Run development server

Open terminal and write `npm start`.

If it cannot compile your code, you can the the error(s) on the terminal.

Else the serveur start and open automatically your default browser on the developement page (http://localhost:8080).

While the server running, you can modify your code and each time you save, the server will reload with your updated code and refresh your browser.

## Compilation for production

Open terminal and write `npm run build`.

Now the folder `/dist`contain the production sources you can upload on your production server.