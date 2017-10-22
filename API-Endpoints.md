### These are some API endpoints which are either unique to solder.js or are not documented on solder.io, please refer to [the official documentation](http://docs.solder.io/docs/api) for further help.

## `/api/resources/:slug/:resource`

This endpoint is used get any required resources from the modpack.

`/api/resources/my_modpack/icon.png`

> Returns an image

## `/api/verify/:apikey`

This endpoint is used by Technic to verify if it is able to use the Solder install.

`/api/verify/aaaabbbbccccddddeeeeffffgggg`

> Returns information which determines if the key is valid.