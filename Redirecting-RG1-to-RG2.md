It is possible to redirect existing links from RG1 to RG2 using a .htaccess file. The following rules work successfully for the routegadget.co.uk installation, but as ever with this sort of thing you probably need to test it quite carefully.

    RewriteEngine on
    # make sure www is there: may not be needed for your installation...
    RewriteCond %{HTTP_HOST} ^([a-z.]+)?routegadget\.co\.uk$ [NC]
    RewriteCond %{HTTP_HOST} !^www\. [NC]
    RewriteRule .? http://www.%1routegadget.co.uk%{REQUEST_URI} [R=301,L]
    
    # if a call to RG1
    RewriteCond %{REQUEST_URI}  /reitti\.cgi [NC]
    # and query string exists
    RewriteCond %{QUERY_STRING} ^act=map\&id=(.+)\&kieli=$ [NC]
    # pass id to rg2: NE prevents # turning into %23; R forces redirect; L stops processing further rules
    RewriteRule .* /rg2#%1? [R=301,NE,NC,L]
    
    # call to display RG1 index page
    RewriteCond %{REQUEST_URI}  /reitti\.cgi [NC]
    # no query string: this allows ?RG1 (or anything) to revert to RG1
    RewriteCond %{QUERY_STRING} ^$ [NC]
    # redirect to RG2 index page
    RewriteRule .* /rg2 [R=301,NC,L]


The result of the above should be that:
* All links to the old RG1 index page (ending reitti.cgi) now automatically redirect to the RG2 index page.
* All links to an RG1 event (with format reitti.cgi?act=map&id=XXX&kieli=) now automatically redirect to that event in RG2.

This may cause problems for people who can't get RG2 to run. The best solution is to upgrade your browser. The workarounds are:

1) for the index page add "?RG1" at the end of an existing link, so for example use http://www.club.routegadget.co.uk/cgi-bin/reitti.cgi?RG1

2) for a specific event add "&RG1" to the end of the existing link, so for example use http://www.club.routegadget.co.uk/cgi-bin/reitti.cgi?act=map&id=156&kieli=&RG1