To make authorized requests to ESI you need to attach a token to the request

```JS
const Esi = require('node-esi');
const Token = require("./location_to_token");

const token = Token.someWayToFindAToken();
Esi('characters/123/assets', { token });
```

The token should be class with some specific properties and functions

```JS
class Token {
  isExpired() {
    // returns if the token is expired or not
  }

  refresh() {
    // code that will refresh the token, should probably return self
  }

  get access_token() {
    // returns the access token for the token
  }

  get character_id() {
    // returns the character_id for the token
  }
}

```

Finally attach the token class to node esi with

```JS
const Esi = require('node-esi');
const Token = require("./location_to_token");

Esi.defaults.model = Token;