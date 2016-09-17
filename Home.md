Welcome to the XenAPI wiki!

Addon page on Xenfro page: [XenForo PHP REST API](https://xenforo.com/community/resources/xenapi-xenforo-php-rest-api.902/)

# Installation

The api.php goes in the root of the XenForo installation.

To run change the API key by replace the REPLACE_THIS_WITH_AN_API_KEY with your desired API key.
`$restAPI = new RestAPI('REPLACE_THIS_WITH_AN_API_KEY');`

or send hash in format: `username:hash`, where hash is result [authenticate](https://github.com/Contex/XenAPI/wiki/REST-API-Actions#authenticate) action.

