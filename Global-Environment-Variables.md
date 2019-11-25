Environment variables are what I use to make things easier. Instead of typing in these variables for every container, I use the environment variables. If I ever have to change them, I can change them in a single place, run the compose files again, and everything will be updated accordingly. To change your environment variables, use the command `sudo nano /etc/environment` and add any new lines to the bottom of that file with a single variable on each line.

## ${PUID} and ${PGID}
`PUID` is the user ID of the host operating system. You can find this by using the `id` command. For example, my host operating system user is "ltm". With that, as you can see in the image below, that would put my `PUID` as 1000.

`PGID` is the Docker group number. It can be obtained the same way as your PUID. If you haven't added your user to the Docker group, you can do that with `sudo usermod -aG docker $USER`.

![Command line usage](https://cdn.discordapp.com/attachments/575270667361189890/648637736139620362/Capture.PNG)

## ${TZ}
This is your timezone. You can find a list of all timezone codes on [Wikipedia](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones). You should grab the timezone from the `TZ database name` column. In my case, I use `America/New_York`.

## Environment so far
> PUID=1000
> PGID=999
> TZ=America/New_York

Be sure to logout and lock back in or restart the server for the environment variables to take effect.

***
While these are the only 3 that you need for most containers, I use [Traefik](https://hub.docker.com/_/traefik) as a reverse proxy. Therefore, I do add a few more variables to make things a little easier on myself.

## Domain
You will need a domain for this to work.