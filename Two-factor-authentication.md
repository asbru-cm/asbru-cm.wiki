This [initial quick](https://github.com/asbru-cm/asbru-cm/issues/300) note has been written by [Tomaz Strukelj](https://github.com/torson) and commented by [Walter C](https://github.com/wcasanova)

***

You can use Two-factor authentication [(2FA)](https://en.wikipedia.org/wiki/Multi-factor_authentication) Time-Based One-Time Password ([TOTP](https://www.ietf.org/rfc/rfc6238.txt)) with Ásbrú Connection Manager !

You just need to select ```Manual``` under ```Authentication```.

You'll also need to use a private key authentication and, on the server, to setup [google-authenticator](https://github.com/google/google-authenticator-libpam) to enable 2FA TOTP.

One extra surprise/convenience is that even though that next to ```Manual``` it says it will not auto-login and that you need to manually enter the user name ... it does use the username set under "User / Password" :)

So the only prompt is for TOTP, after getting past that I got logged in as the user set under "User / Password".

So there is a way to use TOTP without you needing to input your username every time.

***

You also may want to consider other alternatives like [FreeOTP](https://freeotp.github.io/) and/or the [OATH toolkit](http://www.nongnu.org/oath-toolkit/).