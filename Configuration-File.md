### API Name

This determines the application name.

> default: solder.js

```js
const api = 'solder.js';
```

### ExpressJS Port

This determines the port the web server will run on.

> default: 3000

```js
const port = 3000;
```

### Data Storage

This determines where the modpacks / mods will be retrieved from.

> default: ./data/

```js
const data = './data/';
```

### JSON Pretty Print

This determines the level of indentation JSON should have when calling API endpoints. I recommend switching this to 0 for production servers.

> default: 3

```js
const jpp = 3;
```

### Technic Solder API Keys

Add your Technic API keys as a string array.

> default: []

```js
const solder_key = [
    'my_solder_api_key',
    'aaaabbbbccccddddeeeeffffgggg'
];
```

### Technic Key Management TM

This literally has no use, might be useful later though. Modification is not recommended.

> default: 'solderjs_key' 0

```js
const technic_key = 'solderjs_key';
const technic_cat = 0;
```