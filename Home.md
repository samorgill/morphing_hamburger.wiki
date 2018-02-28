Welcome to the morphing_hamburger wiki!

Set up and go steps

1. Create a project folder and Navigate to it in Terminal (command line etc in Windows).
1. Clone the repository `https://github.com/samorgill/morphing_hamburger.git`
1. Run the command "`npm init`" to initialise an empty repository (You can press enter through all the options it gives you).
1. Run "`npm install node-sass nodemon --save-dev`". This will allow you to compile your .scss files to .css.
1. In your "package.json" file, under "scripts" add the following commands:
`"start": "concurrently \"node app.js\" \"npm run watch-css\" ",`
`"build-css": "node-sass --include-path scss src/input.scss src/styles.css",`
`"watch-css": "nodemon -e scss -x \"npm run build-css\" "`
1. Back in terminal run "`npm install concurrently --save`"
1. Run "`npm start`" to compile your scss file.
1. Play.