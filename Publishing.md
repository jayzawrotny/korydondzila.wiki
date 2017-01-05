## Overview
This page covers how to login to the server via the SFTP protocol so you can upload the compiled sources in the `dist` folder at your discretion.

## Setting up an SFTP Client
While you can use a CLI based SFTP uploader I would recommend any one of these free clients to keep things moving faster. FileZilla was a former personal favorite on Windows. 

http://www.sftp.net/clients

After installing the client of your choosing, identical settings will be required to connect to the server.

```
server: korydondzila.com
username: kory
password: a************************* // sent personally
```

Then try connecting. If the connection is successful you should see a listing with a single directory.

```
public_html/
```

That `public_html` folder is the root of korydondzila.com. Any file in that directory is accessible via `korydondzila.com/<filename>`.

## Uploading files

Once you are able to connect you may publish your changes to the site. Make sure you are connected to the SFTP server from your client and browse to the `public_html` directory.

1. Run `gulp build` one last time to make sure all the static assets have been generated.
2. Select or drag any files from the `dist` source directory on your local machine
3. Drag the selected `dist` files to the contents of the `public_html` directory.

If a prompt asks you to overwrite an existing file you may want to specify the "yes" option to keep the site up to date with the latest compiled source.

## Testing

It is highly recommended that you test any changes you make by compiling the static assets and previewing via `gulp sync` before publishing to your site. This will help mitigate the chance of breaking the site making it difficult for users to contact you and leaving them with a bad impression.