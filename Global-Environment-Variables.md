Environment variables are what I use to make things easier. Instead of typing in these variables for every container, I use the environment variables. If I ever have to change them, I can change them in a single place, run the compose files again, and everything will be updated accordingly. To change your environment variables, use the command `sudo nano /etc/environment` and add any new lines to the bottom of that file with a single variable on each line.

## ${PUID} and ${PGID}
`PUID` is the user ID of the host operating system. You can find this by using the `id` command. For example, my host operating system user is "ltm". With that, as you can see in the image below, that would put my `PUID` as 1000.

`PGID` is the Docker group number. It can be obtained the same way as your PUID. If you haven't added your user to the Docker group, you can do that with `sudo usermod -aG docker $USER`.

![Command line usage](https://cdn.discordapp.com/attachments/575270667361189890/648637736139620362/Capture.PNG)

## ${TZ}
This is your timezone. You can find a list of all timezone codes on [Wikipedia](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones). You should grab the timezone from the `TZ database name` column. In my case, I use `America/New_York`.

## ${DOCKERDIR}
I like to keep all the data of my containers in one place which is in my home folder in a Docker subdirectory. It just makes things easier in the long run if I have to move my data to a new host.



## Environment so far
```
PUID="1000"
PGID="999"
TZ="America/New_York"
```


***
# Traefik
While these are the only 3 that you need for most containers, I use [Traefik v1](https://hub.docker.com/_/traefik) as a reverse proxy. Therefore, I do add a few more variables to make things a little easier on myself. I do plan on switching to Traefik V2 when I have enough time to play with it and get it working.

Using a reverse proxy makes it far easier to access your containers. Instead of opening multiple ports on your router (one per app) to access the container outside of your network, you can open 2 ports (80 and 443) and have the reverse proxy direct the traffic to the correct container. For example, instead of using `yourDomain.com:36729` to access a container, I can use `container.yourDomain.com` to access it. Much easier to remember!

## ${DOMAIN}
You will need a domain for this to work. I currently use [Namecheap](https://www.namecheap.com/) but am thinking about changing to [Cloudflare](https://www.cloudflare.com/products/registrar/) when I am up for renewal. I like them because they both provide free whois protection. This makes it so that your public name and address are hidden from any whois search. It doesn't need to be a .com domain. It can be any one that you want. I will create another article on how to set it up.

There are free providers out there like [DuckDNS](http://www.duckdns.org/) and [Afraid](http://freedns.afraid.org/) that would allow you to use a free domain but it is not recommended because you won't be able to use subdomains but would have to use subdirectories. Ex: Instead of `app.example.com`, you would have to use `you.example.com/app/`. This can also cause problems accessing your containers.

I do strongly urge you to purchase a domain through [Namecheap](https://www.namecheap.com/) or even [Google Domains](https://domains.google/). Cloudflare only allows transfers at the time of writing. It should only cost you about $12/yr for a .com domain. I also use cloudflare for my DNS management but I will go through all that setup on a different wiki page.

`DOMAIN="yourDomain.com"`

## ${CLOUDFLARE_EMAIL} and ${CLOUDFLARE_API_KEY}
In order for you to be able to use Traefik with Cloudflare, you will need to provide your login email and Cloudflare Global API key. This is so that Traefik can configure the SSL certificate automatically with your subdomain.

## ${EMAIL}
In order for Traefik to automatically register a SSL certificate (enabling HTTPS), you need to provide an active email. Don't worry, they won't spam you. I only get emails from them if one of my certificates is about to expire but Traefik takes care of that automatically. You can get a free email through [Gmail](https://mail.google.com).

`EMAIL="yourEmail@gmail.com"`

## ${HTTP_UN} and ${HTTP_PW}
Since Traefik v1 has no authentication method, we will want to add a basic login. Without this, anyone that happens to come across your Traefik dashboard will be able to see all of your reverse proxied containers and ports. So to do this, we will generate a HTTP password that will present you a login box when you try to access the Traefik dashboard. You can also use this in any container to add a bit of security.

To generate a hashed HTTP login, you can use [this  generator](http://www.htaccesstools.com/htpasswd-generator/). Enter in the username and password you would like to use and then click on the "Create .htpasswd file" button. For example, I will use user/password as an example. The generated hash would look like: `user:$apr1$LacARpnj$6e7ShyCy4FzyNebKNme6h.` In the container environment, you would then use `- 'traefik.frontend.auth.basic.users=${HTTP_UN}:${HTTP_PW}'` to set up the authentication. Now when you try to access the Traefik dashboard, you'll have to log in before anything pops up.

## Traefik Environment
This is what my environment is for Traefik:

```
DOMAIN="yourDomain.com"
EMAIL="your@email.here"
HTTP_UN="user"
HTTP_PW="$apr1$LacARpnj$6e7ShyCy4FzyNebKNme6h."
CLOUDFLARE_EMAIL="your.cloudflare.login@email.here"
CLOUDFLARE_API_KEY="ikuyuiyk4384yhfaiuf8075gf97865dfg9s8"
```

(Obviously, I would not be putting my real passwords or API key in here so please don't try.)

## Complete Environment if using Traefik

```
PUID="1000"
PGID="999"
TZ="America/New_York"
DOMAIN="yourDomain.com"
EMAIL="your@email.here"
HTTP_UN="user"
HTTP_PW="$apr1$LacARpnj$6e7ShyCy4FzyNebKNme6h."
CLOUDFLARE_EMAIL="your.cloudflare.login@email.here"
CLOUDFLARE_API_KEY="ikuyuiyk4384yhfaiuf8075gf97865dfg9s8"
```

***
# Final step
Once you are done setting up your environment variables, you need to either `logout` and log back in to your account on the server, restart (sudo shutdown -r now) the server, or run `exec bash` for your environment variables to take effect.