# The app
Built rms-sparklines-styleguide using @angular/cli
* its unit tests are not being used right now
* it has a very simple integration test

# The continous integration
<decribe its GitHub repository>

# The continuous build
## The Travis CI build and build badge
<describe the Travis CI `.travis.yml`> portion linked to the build and build badge

# The continous deployment
## The Heroku application
## The Travis CI deployment
### .travis.yml deploy
### server.js
Added a the `deploy` section to the Travis CI YML file to install and build rms-sparklines-styleguide online
- Created a HEROKU application: rms-sparklines-styleguide
-package.json
	- Added a npm script to build rms-sparklines-styleguide ready for product deployment
		"scripts": {
	    	"ng": "ng",
	    	"start": "node server.js",
	    	"build": "ng build",
	    	"test": "ng test",
	    	"lint": "ng lint",
	    	"e2e": "ng e2e",
	    	"postinstall": "ng build --aot -prod"
	  	},
	- Moved
- Build .travis.yml/deploy
	provider: heroku
	app: salty-garden-99842
	api_key:
		secure: <secured key>
	on: dev/0.0.8-alpha.1
	skip_cleanup: true
	email: rodrigomattososilveira@gmail.com
