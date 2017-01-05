## Introduction

Currently, korydondzila.com is a static site that is dynamically generated. In other words we edit small maintainable source files and then compile them into the production-ready assets that we publish to the web. To begin working on the changes you will need to set up your node environment by reading the getting started section below.

## Getting Started

1. Clone the repo by running the following command in a console:
   
   ```
   git clone git@github.com:jayzawrotny/korydondzila.git
   ````
2. Install the latest version of node & npm from https://nodejs.org/en/ or using a linux package manager https://nodejs.org/en/download/package-manager/

3. Install the build tools by entering the source directory and running `npm install`
   
   ```
   cd korydondzila
   npm install
   ```

   Node should then install all the project dependencies listed in `package.json`. You may see a few warnings about out of date packages but for the use case of the site and provided the rate of growth in the node community it is of no concern for now.

4. Install global gulp binary
   
   To run the build commands we need to install the gulp suite globally. Run the following command anywhere in your console.

   ```
   sudo npm install -g gulp
   ```

   Node will then install a global version of Gulp that can be run anywhere on your computer by running `gulp` that looks for a `gulpfile.js` in the current or ancestor directories.

If node finishes installing all the packages successfully you will have all you need to make changes to the site. Proceed to the [Updating the Site](Updating-the-Site) page for more details.