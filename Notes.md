Currently I'm customizing the build directly in the slate-tools folder. I'll write below on how it works as I discover them. 


* Edit build files in `/src`, and run `npm run prepublish` to compile them into `/lib`
* Run Gulp tasks using the compiled gulpfile: `gulp build:css --gulpfile ./lib/gulpfile.js`