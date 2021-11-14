## Lazy loading
HTML supports native lazy loading for images. set this for images that are below viewport.
```
<img loading="lazy" src="..."/>
```
## Best File types
best compression:

WEBP for image <br>
WEBM for video <br>
SVG for vectors <br>
WOFF2 for fonts <br>

## Minify
> prerequisites: `nodejs`, `npm`

install minify globally:
```
npm i minify -g
```
put `minifier.sh` in root directory. comment each file type that you do not want to minify.
> sometimes it has problems in minifying HTML. especifically if it has Django tags.

customize filters used in the minifier (paths, file names, ...). then:
```
sh minifier.sh
```
## Preloading files
you can preload a file (image, font, video, ...) on which page load depends.
```
<link rel="preload" as="font" href="/fonts/custom-font.woff" type="font/woff2" crossorigin="anonymous">
```