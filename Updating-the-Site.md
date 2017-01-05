## Changing Source Files

All aspects of the site are compiled from other source files. These source files are located in the `src` directory in the root project folder.

- Coffee - Is the javascript source written in the coffeescript language that is transpiled into browser-safe js
- SASS - Is the presentational look & feel of the site that is compiled into CSS.
- Jade - Is the HAML-like source that is compiled into the site's HTML

## Editing the Source

Edit any of the source files in the `src` directory, then run one of the build commands from the following building the source section below. 

## Building the Source

After editing the source files you can compile them into their corresponding output formats. Each language has its own command plus a build command that handles them all. Each language is compiled through a popular build pipeline framework known as Gulp.

### All together

In the root source directory run the following command:

```
gulp build
```

Gulp will then run the build task and compile all the js, css, and html into the `dist` folder. Anything generated in the `dist` folder can then be previewed or published to the website through FTP. See the [Publishing](Publishing) page for more details.

### The JS

```
gulp coffee
```

Compiles all the coffee/*.coffee script files to browser-friendly javascript by bundling and transpiling through a module called webpack.

```
gulp coffee --watch
```

Runs a development-only watcher that produces non-minified javascript source that can run in a browser. When a `coffee/*.coffee` file is changed the coffeescript is compiled again but by only updating the changed files resulting in much faster builds. This process is called incremental building. If an error in the resulting JavaScript occurs a source map is generated inline to tell the browser which .coffee file contains the offending source.

> **NOTE**: You should never publish the development source to github or publish it to the website. Always run `gulp coffee` to create a fresh build of the coffeescript that is production ready.

### The CSS

```
gulp sass
```

Compiles all the sass/*.sass files to browser-friendly CSS through the gulp-sass plugin.

### The HTML

```
gulp jade
```

Compiles all the jade/*.jade templates to a single browser-friendly HTML file


## Previewing changes

When you are ready to start editing the site you can run the following command to launch a locally accessible development server:

```
gulp sync
```

Once that command finishes booting up the server you can visit [http://localhost:3000/] in your browser to view a preview of the compiled assets. If the changes look as intended you can update the main source repo on github by running:

```
git add <file> [...<file>]
git commit
git push origin
```

Check out the page on [Publishing](Publishing) to learn how to publish your compiled assets.