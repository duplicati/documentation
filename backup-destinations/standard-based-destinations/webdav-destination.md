---
description: This page describes the WebDAV storage destination
---

# WebDAV Destination

The WebDAV protocol is a minor extension to the HTTP protocol used for web requests. Because it is compatible with HTTP it also supports SSL/TLS certificates and verification similar to what websites are using.

## User interface

<figure><picture><source srcset="../../.gitbook/assets/Screenshot 2025-11-03 at 14.55.28.png" media="(prefers-color-scheme: dark)"><img src="../../.gitbook/assets/Screenshot 2025-11-03 at 14.55.21.png" alt="Showing the options needed for configuring the WebDAV connection"></picture><figcaption></figcaption></figure>

To use the WebDAV destination you must enter: server, path on server, username and password. Depending on your setup, you may also need to add some advanced options as explained below.

## URL format for Commandline

To use the WebDAV destination, you can use a url such as:

```
webdav://<hostname>/<path>
  ?auth-username=<username>
  &auth-password=<password>
```

You can supply a port through the hostname, such as `webdav://hostname:8080/path`.

## Nextcloud and ownCloud

From canary 2.4.1.104 (2026-12-05) and beta 2.4.2.0, Nextcloud and ownCloud can be picked as a destination in the user interface. They are not a separate destination: the fields are turned into a WebDAV URL that stores the files under the WebDAV folder of the user,

```
webdav://<server>[:<port>][/<installation path>]/remote.php/dav/files/<username>/<folder>
  ?auth-username=<username>
  &auth-password=<password>
```

To set it up, enter the server, the username and password, and the folder to store the backup in. Use SSL unless the server is only reached on a trusted network. If the account uses two-factor authentication, create an app password in the security settings of Nextcloud or ownCloud and use it as the password. The new user interface has a few more fields:

* The WebDAV URL shown in the settings of the Files app can be pasted into the server field, and the server, port, installation path, user ID and folder are filled in from it.
* The installation path is the part of the address before `remote.php`, when Nextcloud or ownCloud is installed in a subfolder of the server.
* The WebDAV user ID is the user in the WebDAV URL. It is only needed when it differs from the login name.

When a backup is edited, a WebDAV URL with `/remote.php/dav/files/` in it is shown as a Nextcloud or ownCloud destination again. The old user interface only does this when the user in the path is the same as the username. On the command line, use the URL above with the WebDAV destination.

## Using WebDAV as a remote source

From canary 2.4.2.102 (2026-12-26) and beta 2.4.2.2, the files on a WebDAV server can be included in a backup as a [remote source](../../detailed-descriptions/configuration-and-management/remote-sources.md). All files in the folder and its sub-folders are included.

In the user interface, click "Add remote path" on the "Source Data" step and pick "WebDAV". For files on a Nextcloud or ownCloud server, pick "Nextcloud / ownCloud" instead and enter only the folder. The path to the files of the user is added for you.

On the command line, add the URL as a source path:

```
duplicati-cli backup <destination url>
  "@/remote/share|webdav://<hostname>/<path>?use-ssl=true&auth-username=<username>&auth-password=<password>"
```

### Calendars and address books

CalDAV calendars and CardDAV address books are WebDAV folders, so they can be backed up in the same way. Each event is a `.ics` file, and each contact is a `.vcf` file. Use the address of the calendar or address book as the path. The address depends on the server, for example:

| Server                 | Calendar                                              | Address book                                                    |
| ---------------------- | ----------------------------------------------------- | --------------------------------------------------------------- |
| Radicale               | `<username>/<calendar>`                               | `<username>/<address book>`                                     |
| Nextcloud and ownCloud | `remote.php/dav/calendars/<username>/<calendar>`      | `remote.php/dav/addressbooks/users/<username>/<address book>`   |

The events and contacts are stored exactly as the server returns them. The properties of the calendar or address book itself, such as its display name and color, are not files and are not backed up.

The files are restored to a local folder. They are not written back to the server, so import the restored `.ics` and `.vcf` files with a calendar or contacts program.

## Authentication method

There are three different authentication methods supported with WebDAV:

* Integrated Authentication (mostly on Windows)
  * Use `--integrated-authentication=true`to enable. This works for some hosts on Windows and most likely has no effect on other systems as it requires a Windows-only extension to the request and a server that supports it.
* Digest Authentication&#x20;
  * Use `--force-digest-authentication=true` to use Digest-based authentication
* Basic Authentication
  * Sending the username and password in plain-text. This is the default, but is insecure if not using an SSL/TLS encrypted connection.

You need to examine your destination servers documentation to find the supported and recommended authentication method.

## Encryption and Certificates

To use an encrypted connection, add the option `--use-ssl=true` such as:

```
webdav://<hostname>/<path>
  ?auth-username=<username>
  &auth-password=<password>
  &use-ssl=true
```

This will then use an HTTPS secured connection subject to the operating system certificate validation rules. If you need to use a self-signed certificate that is not trusted by the operating system, you can use the option `--accept-specified-ssl-hash=<hash>` to specifically trust a certain certificate. The hash value is reported if you attempt to connect and the certificate is not trusted.

This technique is similar to certificate pinning and prevents rotating the certificate and blocks man-in-the-middle attacks. If you are using the graphical user interface, the "Test now" button will detect untrusted certificates and ask to pin the certificate.

For testing setups you can also use `--accept-any-ssl-certificate` that will disable certificate validation. As this enables various attacks it is not recommended besides for testing.

If the revocation status of the certificate cannot be checked, for instance because the revocation server is offline, the option `--ignore-revocation-failure` ignores that failure. This option is available from Duplicati 2.4.0.0.

### Client certificates

Some WebDAV servers require the client to authenticate with a TLS client certificate. From canary 2.4.1.103 and stable 2.4.1.1, set `--webdav-client-certificate` to the path of a PKCS#12 file (`.pfx` or `.p12`) that holds the client certificate and its private key. If the file is protected with a password, set it with `--webdav-client-certificate-password`:

```
webdav://<hostname>/<path>
  ?use-ssl=true
  &webdav-client-certificate=/path/to/client.pfx
  &webdav-client-certificate-password=<password>
```

The certificate is presented to the server when the server asks for one. It can be combined with the other authentication methods.

## Listing files

Duplicati lists the files on the server with a WebDAV `PROPFIND` request. If the listing fails or returns wrong file names, these options can help:

* `--use-extended-propfind=true` sends a request body that explicitly asks for all properties, instead of an empty body. This is required for some servers.
* `--use-legacy-parsing=true` uses the older logic to read the file names from the response. The current logic already falls back to the older logic for names it cannot read, so this is only needed if the current logic returns wrong names.
* `--debug-propfind-file=<path>` writes the response from the server to the given file, which is useful when reporting a problem with the listing. The file is overwritten on each listing.
