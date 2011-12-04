## 1.0
1.0 was the previous master branch without Paperclip, Resque and Foreman.

## 1.1 Resque
Includes Paperclip for thumbnail / version generation, cached on Amazon S3 and processed in the background by Resque.
Deployed for Foreman process management.
Redis server (for Resque) is on redistogo.com

### Todo

* Figure out why I can't create more than 1 worker with Foreman (V)
* Secure /resque (V)
* Secure admin (V)
* More stats in admin
 * Resque jobs running?
 * Is everything cached? (V)

## 1.2 Cleanup

### Todo

* Allow Dropboxr to run without Resque / Redis
* Change Amazon S3 server from US to EU (shoud be faster, right?)

## 1.3 Management
Allow deletion (excluding) of album and photos.

### Todo

## 1.3 Generic install
Allow a full installation:

* User can use his own Dropbox application keys
* User can set up his own admin credentials

### Todo