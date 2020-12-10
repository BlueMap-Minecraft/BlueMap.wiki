If you don't like BlueMaps builtin webserver or you just need more advanced features, you can host BlueMap on external webservers like [NGINX](https://www.nginx.com/) or [Apache](https://httpd.apache.org/). For this to work you need to do some configuration:

## The goal
BlueMap renders and saves the map in a lot of small parts called "tiles". Those tiles are saved in individual files in a tree-like folder-structure here: `<webroot>/data/<map-id>/`. The file-data is in [json](https://www.json.org/json-de.html)-format. But the files are also compressed with [GZip](https://en.wikipedia.org/wiki/Gzip). The problem now is, that the web-app (browser) is asking for the uncompressed .json files, but a normal webserver only finds the compressed ones. 

**For example:** the web-app is asking for a tile: `/data/world/hires/x9/z-8.json`. If your webserver is now searching for that file, it will not find it, because the file it needs is actually this one: `/data/world/hires/x9/z-8.json.gz`! And on top of that it is compressed. 

**So we need to do two things:**
- Internally redirect the request to the .gz variant of the file
- Tell the browser that the file we send is actually GZip compressed and the browser has to decompress it before giving it to the web-app. *(We can do this with the [http-header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers) `Content-Encoding: gzip`)*

## NGINX
With NGINX it is actually only one config-line that does both things: `gzip_static always;`

So with some context your website-config could look like this:
```nginx
server {
  listen 80;
  server_name yourdomain.com;

  # path to bluemap-webroot, bluemap can also be used in a sub-folder .. just adapt the paths accordingly
  root /var/www; 
  
  location / {
    try_files $uri $uri/ =404 ;
  }
  
  # We only want the map-tiles, so only files in the data/ folder should use this setting
  location /data/ {
    gzip_static always;
  }
}
```

## Apache
I am not using Apache and i have not tested this myself, but here is a solution from [@kencinder](https://github.com/kencinder) as an example configuration:
```apache
DocumentRoot /var/www/
<Directory /var/www/>
  allow from all
  Options FollowSymLinks
  Require all granted
  SetEnv no-gzip

  RewriteEngine on

  # Make sure the browser supports gzip encoding before we send it
  # without it, Content-Type will be "application/x-gzip"
  RewriteCond %{HTTP:Accept-Encoding} \b(x-)?gzip\b
  RewriteCond %{REQUEST_FILENAME}.gz -s
  RewriteRule ^(.+) $1.gz [L]

  # Also add a content-encoding header to tell the browser to decompress
  <FilesMatch .gz$>
    ForceType application/json
    Header set Content-Encoding gzip
  </FilesMatch>
  
</Directory>
```
*(this needs the HEADERS and REWRITE mods for Apache enabled)*

## Caddy
Here is a solution from [@mbround18](https://github.com/mbround18) if you are using [Caddy](https://caddyserver.com/). This example also has a proxy for `/live/*` included. *(See [Live updates](#live-updates) below)*
```
http://your-domain {
  root * /usr/share/caddy/
  file_server

  reverse_proxy /live/*  http://127.0.0.1:8100

  @JSONgz {
    path *.json
    file {
      try_files {path}.gz
    }
  }

  route @JSONgz {
    rewrite {http.matchers.file.relative}
    header Content-Type application/json
    header Content-Encoding gzip
  }

}
```


## Live updates
If you are using a plugin/mod you usually have live- player-markers on your map. For those to work with an external web-server you will need to proxy requests to `/live/*` to the builtin web-server. 

*(config examples for this are [WIP](https://en.wikipedia.org/wiki/Work_in_process) ^^)*