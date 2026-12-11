# Step 2: Install osTicket

> Always use the current osTicket release and the PHP version its installer asks for. Older tutorials list outdated versions. The installer's requirement check tells you what is missing, so read it and fix each item.

## Install the web stack

```
sudo apt install -y apache2 mariadb-server php libapache2-mod-php php-mysql php-gd php-intl php-xml php-mbstring php-apcu php-zip unzip
```

If the osTicket installer lists an extension that is still missing (for example IMAP for fetching email), install the matching `php-` package for your PHP version and restart Apache:

```
sudo systemctl restart apache2
```

## Create the database

```
sudo mysql
```

```sql
CREATE DATABASE osticket CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'osticket_user'@'localhost' IDENTIFIED BY 'CHANGE_ME_TO_A_STRONG_PASSWORD';
GRANT ALL PRIVILEGES ON osticket.* TO 'osticket_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

Use your own strong password and do not put it in this repo.

## Download and place osTicket

1. Download the latest release zip from the osTicket GitHub releases page (github.com/osTicket/osTicket/releases) to the server, for example with `wget <release zip URL>`.
2. Unzip it and copy the `upload` folder to the web root:
   ```
   unzip osTicket-*.zip -d osticket-files
   sudo mkdir -p /var/www/html/osticket
   sudo cp -r osticket-files/upload/* /var/www/html/osticket/
   ```
3. Create the config file and set permissions for the install:
   ```
   cd /var/www/html/osticket
   sudo cp include/ost-sampleconfig.php include/ost-config.php
   sudo chown -R www-data:www-data /var/www/html/osticket
   sudo chmod 0666 include/ost-config.php
   ```

## Run the web installer

1. Open `http://<server-ip>/osticket/setup/` in a browser.
2. Read the requirement check and fix anything marked missing.
3. Enter the helpdesk name, a default email address, the admin account details and the database details from above.
4. Finish the install.

## Lock it down after installing

```
sudo chmod 0644 /var/www/html/osticket/include/ost-config.php
sudo rm -rf /var/www/html/osticket/setup
```

- Staff panel: `http://<server-ip>/osticket/scp/`
- User portal: `http://<server-ip>/osticket/`

Take a snapshot named `osticket-installed`.

## If something goes wrong

- Blank page or error: check `/var/log/apache2/error.log`
- Missing extension: install the package named in the installer and restart Apache
- Cannot write config: check the file owner and permissions from the steps above

## Evidence to capture

- The installer's requirement check (all green)
- The staff panel login page and dashboard
- The user portal home page

Save screenshots in `assets/screenshots/02-install/`.
