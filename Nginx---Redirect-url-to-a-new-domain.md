Example:

old url -> http://olddomain.com/path/to/old-url/
new url -> http://newdomain.com/path/to/new-url/

Add this to olddomain.com nginx.conf server block and reload nginx config.

location ~* /old-url/$ {
rewrite ^ http://newdomain.com/path/to/new-url/ permanent;
}