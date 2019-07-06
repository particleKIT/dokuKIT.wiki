# DokuKIT Template

## Prerequisites
Dokukit works very well with the "niceurls" options from Dokuwiki. To use this feature your Webserver has to allow URL Rewrites through .htaccess files, e.g. for apache2:

```
<Directory /path/to/dokuwiki>
AllowOverride all
</Directory>
```

Then rename the ``.htaccesss.dist`` from the dokuwiki root dir into ``.htaccess`` and uncomment all rewrite rules there. Afterwards, go to  _Admin Interface_ :arrow_forward: _Configuration Settings_ :arrow_forward: _Section: Advanced_ and set "niceurls" to ".htaccess" as well as the "usesplash" option.


## Installation through Admin Interface
  * Login as Admin,
  * got to _Extension Manager_ :arrow_forward: _Search and Install_,
  * Search for "dokukit",
  * click "Install",
  * go to _Admin Interface_ :arrow_forward: _Configuration Settings_,
  * choose template "dokukit", scroll down and click "Save".

## Manual Installation
Install it on your web server:
```  
cd /path/to/dokuwiki/lib/tpl/
git clone https://github.com/particleKIT/dokuKIT.git dokukit
chown -R webserver-user:webserver-group dokukit/
```
and enable it from the admin panel.
 
After enabling it, there are new config fields on the configuration site. You can also style the template (institute logo...).

## Common Plugins
List of recommended Plugins that were tested and integrated with dokukit.  
They all can be installed from the Admin panel.
  * [[Definition List|http://www.dokuwiki.org/plugin:definitionlist]]
  * [[hidden|http://www.dokuwiki.org/plugin:hidden]] add spoiler function
  * [[include|http://dokuwiki.org/plugin:include]] other pages content
  * [[IPGroup|https://www.dokuwiki.org/plugin:ipgroup]] connect permissions to ipranges
  * [[MathJax|https://www.dokuwiki.org/plugin:mathjax]] common latex syntax
  * [[Move|http://www.dokuwiki.org/plugin:move]] pages and namespaces
  * [[Sortable|http://www.dokuwiki.org/plugin:sortablejs]] tables
  * [[translation|http://www.dokuwiki.org/plugin:translation]]s
  * [[Upgrade|http://www.dokuwiki.org/plugin:upgrade]] Dokuwiki through its webinterface
  * [[TableWidth|https://www.dokuwiki.org/plugin:tablewidth]] set static width of columns