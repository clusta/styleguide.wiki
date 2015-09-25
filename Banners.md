# Guidelines

### You _must_
* provide all work white label
* provide all source files
* provide all batch files used to compile or package the distribution files

### You _must not_
* include a copyright, credit or personal names to source code
* include tracking codes or calls to external servers that identify you without approval
* use or convert fonts without a confirmed web license

### You _should_
* include a readme.txt file with short installation, compilation and distribution instructions
* list all open source or commercial code libraries used
* provide signing certificates, credentials and connection strings separately to the source code
* ensure the files can be previewed locally and, where possible, without an internet connection
* minimise duplication of code and assets by using library folders 

### You are _recommended to_
* use Git or other distributed source control to track changes
* not use JQuery or JQuery animate() unless essential as CSS Transitions and CSS Animations are preferred
* use GSAP (TweenLite) for complex animations
* use mobile variants of libraries eg. Zepto not jQuery 2.X, TweenLite not TweenMax
* use SVG for logos and other vector graphics where possible
* use Gulp or Grunt to flatten the folder structure of output files into a single folder
* use Gulp or Grunt to generate sprite sheets eg. spritesmith
* use Gulp or Grunt to optimize pngs and jpgs eg. imagemin
* use Gulp or Grunt to inline CSS, scripts and images with datauri into pages
* use 4 spaces for indentation in source files
* remove all unused code files and code lines in preference to commenting out code blocks
* use system fonts where possible
* use WOFF font format only as supported by target devices
* use MP4 video format only as supported by target devices
* not minimise javascript and css for banner projects
* make the full background the clickthrough eg. body tag or main container
* only use vendor prefixes in CSS where necessary according to caniuse.com as browser requirements are generous
* try to make banners just 3 - 4 files ie. index.html, sprite.png, photo.jpg, backup.jpg if scripts, styles and svgs are inlined into the html file

# HTML5 Banners 

### LCD (Lowest Common Denominator) Specification

* 40Kb initial load (index.html only)
* 100Kb total load for standard banners (index.html plus media) **
* 40Kb backup image (backup.gif or backup.jpg)
* maximum 15 seconds autoplay animation or video
* 24fps maximum
* no looping
* exit named "Background Exit" triggered to landing page
* exit url is valid eg. returns 200 success, correctly encoded url with no spaces
* 1px border (recommend #666666)
* no javascript errors
* no missing files with 404 warnings
* no folders ie. flat file structure
* ad starts on visibility only and after page load
* only one html file with name index.html
* html file is valid HTML5 with <!DOCTYPE html> declaration, html and body tags
* only supported file types eg. html, jpg, png, gif, woff, mp4
* no external referenced files apart from enabler.js or platform specific tracking script
* ad size in html metadata matches format eg. <meta name="ad.size" content="width=300,height=250">
* call to action matches interaction
* works in IE10+, latest Chrome, latest Firefox, Safari 6.0.2+, iOS 7.0+, Android 4.0+
* no visual issues or pixelation
* checked for spelling errors

** 200Kb for rich banners and 4Mb for maximum 30 second user initiated video may be evaluated