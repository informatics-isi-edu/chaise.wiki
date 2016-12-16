1. (Compression for all except images)[https://github.com/informatics-isi-edu/chaise/wiki/Enable-Compression-in-Apache#compression-for-all-except-images]
2. (Compression for static resources)[https://github.com/informatics-isi-edu/chaise/wiki/Enable-Compression-in-Apache#compression-for-static-resourcesjscss--html]

# Compression for all except images
## Installation

Module `Mod_deflate` is included and enabled in the default Apache installation on CentOS 7. To confirm this run `apachectl`, the Apache Server Control Interface, and filter the output with `grep` for the keyword deflate like this:

```shell
$ apachectl -t -D DUMP_MODULES | grep deflate
```

You should see `deflate_module (shared)` if mod_deflate is installed and enabled. If you don't see this, follow these troubleshooting steps:

1. Ensure that the module file is installed. This file is part of the core httpd package which you should already have installed per the previously mentioned prerequisites. By default, it is found in `/etc/httpd/modules/mod_deflate.so`. Also, the web server should be able to open this file. For this purpose mod_deflate.so should have world readable permissions such as 755.
2. Check if the module has been loaded. Open the Apache base modules configuration file `/etc/httpd/conf.modules.d/00-base.conf` and ensure this line is present and not commented out:
```shell
LoadModule deflate_module modules/mod_deflate.so
```

## Configuration

To start using mod_deflate you have to specify which file types should be compressed. On one hand, plain text formats can be greatly reduced in size by compression, and that's why it makes sense to apply it to HTML, CSS, or JavaScript files. On the other hand, many multimedia formats such as Flash and pictures already have compression in them, and additional compression will be futile.

To configure mod_deflate, create a new configuration file `/etc/httpd/conf.d/mod_deflate.conf` with the sample code:
```shell
<IfModule mod_deflate.c>

  # place filter 'DEFLATE' on all outgoing content
  SetOutputFilter DEFLATE

  # exclude uncompressible content via file type
  SetEnvIfNoCase Request_URI \.(?:gif|jpe?g|png)$ no-gzip dont-vary
  SetEnvIfNoCase Request_URI \.(?:exe|t?gz|zip|bz2|sit|rar)$ no-gzip dont-vary
  SetEnvIfNoCase Request_URI \.pdf$ no-gzip dont-vary

  # Force proxies to cache compressed & non-compressed files separately.
  <IfModule mod_headers.c>
    # properly handle requests coming from behind proxies
    Header append Vary User-Agent
  </IfModule>

</IfModule>

```
The above code means that compress files whose extensions are not `gif|jpe?g|png|rar|zip` (images, zip and rar files) through the standard Apache `SetOutputFilter Deflate` directive.

**NOTE**: Don't forget to restart Apache if you have had to make a change in the Apache configuration. The restart command is `sudo apachectl restart`.


# Compression for Static Resources(JS,CSS & HTML) 
## Installation

Module `Mod_deflate` is included and enabled in the default Apache installation on CentOS 7. To confirm this run `apachectl`, the Apache Server Control Interface, and filter the output with `grep` for the keyword deflate like this:

```shell
$ apachectl -t -D DUMP_MODULES | grep deflate
```

You should see `deflate_module (shared)` if mod_deflate is installed and enabled. If you don't see this, follow these troubleshooting steps:

1. Ensure that the module file is installed. This file is part of the core httpd package which you should already have installed per the previously mentioned prerequisites. By default, it is found in `/etc/httpd/modules/mod_deflate.so`. Also, the web server should be able to open this file. For this purpose mod_deflate.so should have world readable permissions such as 755.
2. Check if the module has been loaded. Open the Apache base modules configuration file `/etc/httpd/conf.modules.d/00-base.conf` and ensure this line is present and not commented out:
```shell
LoadModule deflate_module modules/mod_deflate.so
```

## Configuration

To start using mod_deflate you have to specify which file types should be compressed. On one hand, plain text formats can be greatly reduced in size by compression, and that's why it makes sense to apply it to HTML, CSS, or JavaScript files. On the other hand, many multimedia formats such as Flash and pictures already have compression in them, and additional compression will be futile.

To configure mod_deflate, create a new configuration file `/etc/httpd/conf.d/mod_deflate.conf` with the sample code:
```shell
<filesMatch "\.(js|html|css)$">
    SetOutputFilter DEFLATE
    # Force proxies to cache gzipped & 
    # non-gzipped css/js files separately.
    Header append Vary Accept-Encoding
</filesMatch>

```
The above code means that when a file matches the extensions `.js`, `.html` or `.css` it will be compressed (deflated) through the standard Apache SetOutputFilter directive. You may add other similar text file extensions found on your site such as `.txt`.


**NOTE**: Don't forget to restart Apache if you have had to make a change in the Apache configuration. The restart command is `sudo apachectl restart`.
