# Step 2: Install osTicket (with aaPanel)

> Always use the current osTicket release and the PHP version its installer asks for. Older tutorials list outdated versions. The installer's requirement check tells you what is missing, so read it and fix each item.

In this lab the web stack (web server, database and PHP) is managed with **aaPanel**, a web control panel running on the Ubuntu Server VM from Step 1. osTicket runs as a normal website inside aaPanel.

## Lab environment for this step

| Item | Value |
|---|---|
| Server OS | Ubuntu Server `<26.04.1 LTS>` |
| aaPanel | `<8.0.8>` |
| Web server | `<Apache 2.4.71>` |
| PHP | `<8.2>` |
| Database | `<MariaDB, 11.8.6>` |
| osTicket | `<v1.18.5>` |
| Site root | `/www/wwwroot/<192.168.29.57>` |

Fill in the versions from aaPanel's **App Store > Installed** list and from the osTicket **Information** page shown in the "Check the result" section.

## Install the web stack with aaPanel

1. Log in to aaPanel and open **App Store**.
   ![aaPanel login status ](../assets/screenshots/02-install/02-aapanel-home-status.png)

2. Install a web server, a database server and the PHP version that the current osTicket release asks for.
   ![aaPanel installed software list ](../assets/screenshots/02-install/03-aapanel-installed-software.png)

3. If the osTicket installer later reports a missing PHP extension (for example IMAP for fetching email), open **App Store**, find the PHP version, go to **Settings > Install extensions**, install the extension and restart PHP from the same page.
   ![](../assets/screenshots/02-install/01-php-version.png)

## Create the website and the database

1. In aaPanel open **Website > Add site**. Use the server IP address (or a lab domain) as the site name and select the PHP version you installed.
2. Create the database in the same dialog, or under **Database > Add database**:
   - Database name: `osticket`
   - Username: `osticket`
   - Password: a strong password of your own. Do not put it in this repo.
   - Charset: `utf8mb4`

   ![aaPanel website list with the osTicket site](../assets/screenshots/02-install/04-aapanel-website-list.png)

   ![aaPanel database list with the osticket database](../assets/screenshots/02-install/05-aapanel-database-list.png)

## Download and place osTicket

1. Download the latest release zip from the osTicket GitHub releases page (github.com/osTicket/osTicket/releases) to the server, for example with `wget <release zip URL>`. Use the aaPanel **Terminal** or SSH.
2. Unzip it and copy the contents of the `upload` folder into the site root. The site root is the osTicket folder itself, so there is no `/osticket/` part in the URL later.

   ```
   cd /www/wwwroot/<site>
   wget <release zip URL>
   unzip osTicket-*.zip -d osticket-files
   sudo cp -r osticket-files/upload/* .
   sudo rm -rf osticket-files osTicket-*.zip
   sudo rm -f index.html
   ```

   The last command removes the default page that aaPanel creates, so it does not hide osTicket.

3. Create the config file and set permissions for the install (aaPanel runs the web server as the user `www`):

   ```
   sudo cp include/ost-sampleconfig.php include/ost-config.php
   sudo chown -R www:www /www/wwwroot/<site>
   sudo chmod 0666 include/ost-config.php
   ```

## Run the web installer

1. Open `http://<demo.lab.local>/setup/` in a browser.
2. Read the requirement check and fix anything marked missing.
3. Enter the helpdesk name, a default email address (a lab address such as `admin@lab.local`), the admin account details and the database details from above (database host `localhost`).
4. Finish the install.

> **Note:** The installer removes itself from use once the install is finished, so these three screenshots were taken on a second, temporary site (`demo.lab.local`) set up the same way. The temporary site and its database were deleted afterwards.

![Installer requirement check, all green](../assets/screenshots/02-install/08-setup-requirements-check.png)

![Installer form filled in (passwords hidden)](../assets/screenshots/02-install/09-setup-form-filled.png)

![Installation completed](../assets/screenshots/02-install/10-install-success.png)

## Lock it down after installing

```
sudo rm -rf /www/wwwroot/<site>/setup
sudo chmod 0444 /www/wwwroot/<site>/include/ost-config.php
```

The first command removes the setup folder. The second removes write access from the config file, as the installer asks.

![Site files in aaPanel: the setup folder is gone](../assets/screenshots/02-install/06-site-files-setup-removed.png)

![Config file permission set to read-only](../assets/screenshots/02-install/07-config-file-permission.png)

## Check the result

- User portal: `http://<site>/`
- Staff panel: `http://<site>/scp/`
- Versions: after logging in, open **Admin Panel > Dashboard > Information** to see the osTicket, PHP and database versions.

![User portal home page](../assets/screenshots/02-install/05-customer-portal-home.png)

![Staff panel dashboard after login](../assets/screenshots/02-install/06-staff-dashboard.png)

![Admin Panel information page with the versions](../assets/screenshots/02-install/07-admin-system-information.png)

Take a snapshot named `osticket-installed`.

## If something goes wrong

- Blank page or error: open the site in aaPanel and check its error log under **Logs**, or look in `/www/wwwlogs/`
- aaPanel's default page shows instead of osTicket: delete the default `index.html` in the site root
- Missing extension: install it from **App Store > PHP > Settings > Install extensions** and restart PHP
- Cannot write config: check the file owner (`www`) and the permissions from the steps above
- Site not reachable from the host PC: check that the VM network adapter is set to Bridged and that port 80 is allowed under aaPanel's **Security** page

## Evidence to capture

Screenshots are saved in `assets/screenshots/02-install/`.

| File | What it shows |
|---|---|
| `01-aapanel-website-list.png` | aaPanel > Website. The osTicket site is listed. |
| `02-aapanel-database-list.png` | aaPanel > Database. The `osticket` database is listed, no password shown. |
| `03-site-files-setup-removed.png` | aaPanel > Files, site root. The `setup/` folder is gone and `include/` is present. |
| `04-config-file-permission.png` | Right-click `include/ost-config.php` > Permission. Shows 444 (read-only). |
| `05-customer-portal-home.png` | The Support Center page of the user portal. |
| `06-staff-dashboard.png` | The Dashboard after logging in at `/scp/`. |
| `07-admin-system-information.png` | Admin Panel > Dashboard > Information. The osTicket and PHP versions used in the lab environment table. |
| `08-setup-requirements-check.png` | Installer requirements page, all green (temporary demo site). |
| `09-setup-form-filled.png` | Installer form filled in, passwords blurred, lab email addresses (temporary demo site). |
| `10-install-success.png` | Installation completed page (temporary demo site). |

The aaPanel login address contains a private security path and the panel has its own credentials. Neither appears in any screenshot, and no password is stored in this repo.
