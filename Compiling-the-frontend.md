Below are the commands to compile frontend resources using Browserify to create the production version of WizardGuard.

node_modules\\.bin\browserify src\bootstrap.src.js > ..\frontend\js\bootstrap.js \
node_modules\\.bin\browserify src\crypto.src.js > ..\frontend\js\crypto.js \
node_modules\\.bin\browserify src\jquery.src.js > ..\frontend\js\jquery.js \
node_modules\\.bin\browserify src\totp.src.js > ..\frontend\js\totp.js \
node_modules\\.bin\browserify -g browserify-css src\bootstrap-style.src.js > ..\frontend\js\bootstrap-style.js \
sass src\theme-dark.src.scss ..\frontend\css\theme-dark.css \
sass src\theme-light.src.scss ..\frontend\css\theme-light.css