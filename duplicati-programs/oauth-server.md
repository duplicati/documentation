---
description: This page describes the OAuth login used by some providers
---

# OAuth Server

[OAuth is an industry standard](https://oauth.net/2/) that allows applications to securely admit third-party access from legitimate users without exposing details, such as real name, passwords, etc.

Many large providers only allow access with OAuth, requiring the user to authenticate that Duplicati may access their resources on their behalf. This generally works by initiating a login request, then redirecting the web browser to the login page, and then delivering a secure access token to Duplicati.

For web-based applications, this is a very smooth process, but for a tool such as Duplicati that needs to run, even when there is no browser or UI available, it is not an ideal solution. The workaround developed for Duplicati is to pre-authenticate with a long-lived token from a place where there is a browser available. Once the token is created, it is returned to the user in the form of an `AuthID` string.

This AuthID can then be used by Duplicati to access resources on the users behalf, acting as a kind of API key. Further details on how the OAuth server works is described in the [forum post on OAuth](https://forum.duplicati.com/t/how-we-get-along-with-oauth/17680).

## Cloud service

Duplicati has a hosted service that can be used to get access to a variety of different storage providers. It is hosted on [Google App Engine](https://cloud.google.com/appengine?hl=en) and the [source code is available](https://github.com/duplicati/oauth-handler).

This service is the default as it is the most convenient for most users. To generate a token, simply visit:

[https://duplicati-oauth-handler.appspot.com](https://duplicati-oauth-handler.appspot.com)

Click the button for your preferred provider, complete the login, and obtain the AuthID, that you can then use on another machine as needed.

The [pCloud](../backup-destinations/provider-specific-destinations/pcloud-destination.md) destination uses a newer hosted service instead:

[https://oauth-service.duplicati.com](https://oauth-service.duplicati.com)

The environment variable `DUPLICATI_OAUTH_SERVICE` changes the default service for all providers, including pCloud. The value is the refresh url of the service, such as `https://oauth-service.duplicati.com/refresh`.

If you are using the UI, you can click the `AuthID` label/link to start the process. Once you complete it, the UI will automatically fill in the ID, no interaction required.

## Removing access

Deleting a backup in Duplicati does not revoke its AuthID. The same AuthID can be used by several backups, so Duplicati leaves it alone, and it keeps working for anyone who has a copy of it. When an AuthID is no longer needed, or may have been seen by someone else, remove the access yourself in one of these ways:

* **Revoke the AuthID** at the service that created it: the [revoke page of the default service](https://duplicati-oauth-handler.appspot.com/revoke), or the [revoke page of the newer service](https://oauth-service.duplicati.com/revoke). This deletes the stored token, so no new access tokens are issued for that AuthID. Every backup that uses the AuthID stops working and needs a new one. An access token that was already issued keeps working until it expires.
* **Remove the authorization for Duplicati at the provider**, say Dropbox or OneDrive, in the security settings of your account. This immediately revokes all tokens issued for your account, so it also stops the other backups that use the account.

An AuthID that starts with `v2:` holds the token itself and nothing is stored at the service, so it can only be revoked at the provider. The [pCloud](../backup-destinations/provider-specific-destinations/pcloud-destination.md) destination uses such AuthIDs.

## Self-hosted server

If you prefer to manage the full cycle and not send tokens into a provider not under your control, you can use the [self-hosted open-source OAuth Server](https://github.com/duplicati/oauth-server). The server is Docker enabled and also available as a [pre-built Docker image](https://hub.docker.com/r/duplicati/oauth-server).

Refer to the [Github documentation](https://github.com/duplicati/oauth-server) for how to configure it. Before you can use the server, you need to obtain a Client ID and Client Secret for the provider you want to support. Refer to the default providers file to see the links to each service, or consult your service provider for details on how to obtain these values.

After you have set up the server, use the option `--oauth-url=<local server url>` to configure Duplicati to use another server to authenticate with.
