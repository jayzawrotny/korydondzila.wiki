## Introduction

Below is an FAQ of where certain types of source files and assets should go while making changes to this site.

## Where do I change the HTML?

The HTML is compiled from jade templates located in the `src/jade` directory and are named like `base.jade`.

## Where do I change the CSS?

The CSS is compiled from sass partials located in the `src/sass` directory and end with the extension `*.sass`.

## Where do I change the JS?

The JavaScript is compiled from coffeescript source files developed in a node.js environment. These are named `*.coffee` and located in the `src/coffee` directory.

## Where do I images?

Images can be placed directly in the `dist/static/images` directory and can be accessed publicly through the URL `/static/images/**/*`.

## Where do I put my downloadable content?

Downloads can be placed in the `dist/static/downloads` directory. Make sure each file has public readable permissions. Downloads can be viewed from the URL `/static/downloads/**/*`.