Since the start of this project, I have done the work in incremental steps. 
It started off with just an ability to scrape prices off the site, store those on my local database and then show a page with all the products with prices. 
This is the MVP.
This was first hosted on heroku (free-tier). 
Heroku allows developers to focus more attention on coding by enabling them to deploy code with standard git commands. 
Developers need not worry about the infrastructure. 
After 2-3 months with each product having daily prices recorded the data increased exponentially. 
The heroku free-tier was now too small for my project. 
Having a voucher for digitalocean, I decided to give it a try. 
This is also when I started picking up dokku. 
Dokku is community supported and emulates heroku's mechanism of hosting your web app on your own server. 
It uses docker containers to containerise your web app into it's own container. 
Any other elements that you would require for your app, you could install dokku plugins and have your app link to the plugins. 
For example, a postgres database could be added via a plugin which would spin up that database in another docker container.  
You then set dokku up with the information your app needs to link to the database and you're done. 
Simple as that!  
Having gotten my own virtual private server, dokku, and my own domain name, I migrated my server. 
The cost of digitalocean seems reasonable, but there will always be cheaper alternative out there. 
At this point I decided to speed up the delivery of the site by using a content delivery network (CDN) service. 
Cloudflare seems to be a good choice. 
CDN services have servers all over the world. 
They provide closer/faster retrieval of contents like javascript, images, videos and stylesheets, while the actual web server could be hosted at a remote location. (For a better explanation, look for me and I will try to draw you a diagram.)
Over time, bugs in the web app have been spotted and fixed, and additional features added. To name a few:
mobile responsiveness
a table remembering a user's preferences
paginating table, rather than displaying 300k+ products on a single page
filtering of products through user input
being unable to retrieve all products from supermarket site
With my cheaper alternative findings, I have decided to move to lunanode for now. 