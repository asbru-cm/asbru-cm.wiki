This [initial quick](https://github.com/asbru-cm/asbru-cm/issues/300) note has been written by [Tomaz Strukelj](https://github.com/torson) and commented by [Walter C](https://github.com/wcasanova)

***

You can use Two-factor authentication [(2FA)](https://en.wikipedia.org/wiki/Multi-factor_authentication) Time-Based One-Time Password ([TOTP](https://www.ietf.org/rfc/rfc6238.txt)) with Ásbrú Connection Manager !

In the ```Connection Details``` settings do this under ```Authentication``` settings block:
- first select ```User / Password``` and set the username
- then select ```Manual```
Even though that next to ```Manual``` it says it will not auto-login and that you need to manually enter the user name, it does use the username set under ```User / Password``` and log you in

After setting this up, The only prompt while connecting is for TOTP.

These instructions assume you're using private key authentication. It might also work for password authentication by adding password along the username but nobody has tested it.

***

On the server side, you may want to setup [google-authenticator](https://github.com/google/google-authenticator-libpam) to enable 2FA TOTP.

You also may want to consider other alternatives like [FreeOTP](https://freeotp.github.io/) and/or the [OATH toolkit](http://www.nongnu.org/oath-toolkit/).
