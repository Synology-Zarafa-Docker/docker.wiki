Page to brainstorm on requirements for the image.

- should be available from the Docker Hub (for easy installation)
 - I get the feeling, that this should not be the goal after all. I looked at the other Docker Apps available on the Synology App Center and they also seem to provide an spk that fetches and starts the container, as well as deals with persistent data. (@fbartels)
- should have automatic Mailserver Postfix integration (aka integrate ToBoso Z-Pull-V-Mail SPK)
- should have more fetchmail options: interval, flush or not, pass to spam-assassin, not run as root
- should either include zarafa admin plugin or features from old Zarafa SPK admin (e.g. fetchmail admin)
- should have database on synology mariadb level, with own user and password called zarafa-hame
 - I am against that idea. Zarafa benefits a lot from tuning the database, were as (especially for beginners) tuning the built in database can be hard (recreating innodb_log_file's for example). Therefore it would be easier to ship a database server as well. (@fbartels)
- should have default mysql backup script to run daily / weekly on Synology / SPK level
- should have log files rotate scripts to avoid overrunning chatty logs like fetchmail or dagent
- should have train spam-assassin as webapp plugin and DSM UI to pass to mail-server spam-assassin-
- should have same as mailserver iplacker / failtoban functionality to block hack attacks
  (main part will be on synology level to gain access to iptables; can be either perl or phyton failtoban)
- Use LDAP for user management
 - focus on using ldap server of synology?
- Should include Z-Push
 - At least Z-Push should be available from an SSL enabled vhost from Synology (Port 443 for outside access, reverse proxy)
 - ~~should take care of Z-Push shortcoming with stalled processes due to php-fpm memory setting
  (http://www.synology-forum.de/showthread.html?61484-Z-Push-verursacht-Probleme-mit-PHP-FPM-%28Webserver-Blockierung%29&p=491878#post491878)~~ As php-fpm won't be used on the diskstation this is not relevant
- should use "Zarafa for home" packages for Outlook access
 - ~~users need to give login credentials for portal.zarafa.com at start to download packages
   (proposed solution: docker package on hub with all but zarafa-licnsed; add this to local package during spk Install once Zarafa home credentials provided)~~ solved at boot tome

- Use a "companion app" to setup LDAP and create the vhost for the reverse proxy?
 - Make the companion app conflict with the default mail station?
- Or create by SPK install scripts the reverse proxy with directory settings in .hhtpaccess to "zarafa" & "z-push"
- How to handle mail workflow?

