# DokuKIT Template
Install it on your webserver webserver:
```  
cd /path/to/dokuwiki/lib/tpl/
git clone https://github.com/particleKIT/dokuKIT.git dokukit
chown -R webserver-user:webserver-group dokukit/
```
and enable it from the admin panel->Configuration.
 
After enabling it, there are new config fields on the configuration site. You can also style the template (institute logo...).

=== Common Plugins ===
List of recommended Plugins. They all can be installed from the Admin panel.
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