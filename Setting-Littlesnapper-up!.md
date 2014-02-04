Here is a democast
 
<a href="http://quick.as/7zoi4wg">http://quick.as/7zoi4wg</a>

first of all, install dependencies by typing: 

```composer install```

next, replace the following in the ```config.ini.php```

###snapchat config

```usr``` = your snapchat username. eg: Evan 

```pass``` = your snapchat password. eg: Ghostface

```delete``` = do you want to delete or keep captured snaps? eg: true

+ _In ALL cases this should be ```true``` as you do NOT need to keep images on your server._ 

```dither``` = image dithering options: ```true``` = dither, ```false``` = threshold


###littleprinter config

```api_key``` = your littleprinter API key.

```server_url``` = your servers root directory that littlesnapper is hosted on.

+ _[ngrok](https://ngrok.com/) is awesome to host local servers securely on the web._ 

```time_to_delete``` = the time you want to delete the image in seconds. eg 20

+	_if you type null or a strange value, littlesnapper defaults to 45 seconds._

_also, make sure your folder **permissions** are setup properly._

and now using php in the command-line, type:

```php littlesnapper.php```
