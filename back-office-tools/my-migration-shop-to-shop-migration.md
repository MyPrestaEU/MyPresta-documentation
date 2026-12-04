---
title: My Migration - PrestaShop migration module documentation and user manual
sidebar:
  label: My Migration - PrestaShop migration module documentation and user manual
description: Configuration and troubleshooting manual for shops that already have My Migration and want to move data from one PrestaShop shop to another.
---

> ⚠️ **Notice:** This is the official documentation for the PrestaShop module.
> - 🛒 **You can find the full commercial specification, changelog, and purchase options on the official product page at MyPresta.eu:** [Buy My Migration - shop to shop migration Module on MyPresta.eu](https://mypresta.eu/modules/administration-tools/my-migration-shop-to-shop-migration.html)
> - 🌐 **Official online documentation hub:** [Read interactive documentation on MyPresta.eu](https://mypresta.eu/docs/back-office-tools/my-migration-shop-to-shop-migration/)
>
> ---


## 1. Requirements

My Migration is installed on two shops: the old shop you move data from and the new shop you move data to.

- PrestaShop 1.7.0.0 up to PrestaShop 9. The two shops can run different versions, for example 1.7 on the old shop and 9 on the new one.
- PHP 7.0 or newer, and at least the PHP version that your PrestaShop release requires.
- cURL on the new shop. When cURL is missing, the module reads the old shop through the PHP address reader (`allow_url_fopen`). When both are missing, the import is blocked.
- The Zip extension is needed to create, upload and download package files, to install plugins and to download a backup as one zip. A direct connection between the shops works without Zip.
- A PHP memory limit of 256M or more is recommended. A maximum execution time of at least 30 seconds is recommended.
- The same version of My Migration on both shops. A different version is shown as a warning before the import.
- No other module is required.
- Without a direct connection between the servers, the move works with a package file that you download from the old shop and upload to the new one.

The import runs in small batches, so a large catalogue does not hit the PHP time limit. It takes longer the more products, images and orders there are. Images and files are sent in smaller batches than records. The new shop needs enough free disk space for the images and files of the old shop. The check before the import compares the free space with the size of the data to transfer.

## 2. Installation

1. Open **Modules**, then **Module Manager**, on both shops.
2. Upload the module zip and click **Install**.
3. Click **Configure** on **My Migration**. The first page asks for the role of the shop.

My Migration does not add an item to the left menu. All work happens on the configuration page. Installation does not clear the shop cache.

![Choosing the role](https://mypresta.eu/docs/images/docs/mymigration-role-choose.webp)

To turn the module off, use the switch in **Module Manager**. The 301 redirects created by an import stop working while the module is off. Customers and employees who still use a password from the old shop cannot log in while the module is off.

To remove the module, click **Uninstall** and confirm. Uninstall removes the role, the connection, the mappings, the import history, the rollback data, the 301 redirects and the plugin settings. The read address of the old shop stops working because its token is removed. Data that was already imported stays in the shop. Backup files, package files, uploaded packages and installed plugins stay on the server. The transformation rules and the update check setting are kept too. Installing the module again starts with no role and an empty history. Earlier imports cannot be rolled back after reinstallation.

## 3. Configuration and daily work

A migration always moves data from shop A (the source) to shop B (the target). The whole process looks like this:

1. On both shops open **Configure** and choose the role. The old shop is **This shop is the source**, the new shop is **This shop is the target**.
2. On the source shop open **Connection**, switch **Read API** on, click **Save** and copy the **Read address**.
3. On the target shop open **Connection**, paste the address and click **Connect**. When the shops cannot reach each other, create a package on the source shop in **Export package**, download it and upload it on the target shop in **Or use a package file**.
4. On the target shop open **Mapping**. Decide only for the items that were not matched automatically: languages, currencies and shops.
5. Optional: open **Rules** and add changes that should happen during the import, for example price multiplication.
6. Open **Scope**. Choose the data, the filters and the options. Click **Run a dry run** first. It shows what would happen and changes nothing.
7. Click **Start import**. The **Import** tab shows the progress. Keep it open until the job is finished.
8. Check the report and the errors. Retry the failed records. If something went wrong, roll the import back from **Import** or **History**.
9. When you are done, switch **Read API** off on the source shop.

The source shop is never changed. Only the target shop writes data. The process ends with the data in the target shop, a report in **History**, and, when you leave **Create 301 redirects** on, redirects from the old addresses to the new pages.

### 3.1 Role of the shop

Open **Modules**, **Module Manager**, **My Migration**, **Configure**. While no role is chosen, the bar at the top shows **Role** with **Selected: Not selected**, and the page shows two choices.

| Choice | At the start | What it does |
|---|---|---|
| **This shop is the source** | not selected | The shop you are moving FROM. The module publishes a private, read-only address protected by a secret token. The target shop reads the catalogue, customers, orders, settings and files (product images, attachments, logos) through that address. Nothing is deleted, modified or locked in this shop. Choose it on the current (old) shop whose data you want to copy, when you want to keep it running untouched during the migration. |
| **This shop is the target** | not selected | The shop you are moving TO. It pulls the data and files and saves them here. You paste the address from the source shop and the module checks the connection. Languages, currencies, shops, carriers and statuses are matched with what already exists, so nothing is duplicated. You choose what to transfer, down to single data types, and start the import. It runs in small batches and can be paused, resumed and rolled back. |

Click **Save role**. The page shows **Role saved.** and opens the **Instructions** tab. If you click **Save role** without choosing a card, the page shows **Choose whether this shop is the source or the target.**

Under the cards, the box **How a migration works** shows the four steps: install the module on both shops, connect, map and choose the scope, import.

To change the role later, click the **Role** box in the top bar. The module asks **Changing the role clears the saved connection. Continue?** Changing the role clears the saved connection and mapping. Data that was already imported stays.

### 3.2 Top bar and help

The top bar shows the module name, the **Role** box and the tabs for the chosen role. **Updates** is always on the right. On the target shop, a green dot next to **Connection**, **Mapping** and **Import** means that the step is done.

Every tab has a **Help** button in the lower right corner. It opens a panel with the sections **What this page does** and **What to configure** for the open tab. The line under the bar describes the open tab in one sentence.

### 3.3 Source shop: Instructions

![Instructions on the source shop](https://mypresta.eu/docs/images/docs/mymigration-source-instructions.webp)

**Checklist for the source shop** shows the state of every step: **Role selected: source**, **Turn on the read API** (with **API is on** when it is done), **Copy the read address**, **Optional: share the password key** and **Switch to the target shop**. The button **Open Connection** leads to the next step.

Below the checklist the page explains what is transferred, what to do before you start, the extra tools, what is not transferred, how a rollback works and what to do after the import. The same sections are described in this manual in chapters 3.7 to 3.13.

### 3.4 Source shop: Connection

![Connection on the source shop](https://mypresta.eu/docs/images/docs/mymigration-source-connection.webp)

This form decides whether the target shop may read the data of this shop.

| Field | At the start | What it does |
|---|---|---|
| **Read API** | No | Lets the target shop read the data of this shop. Switch it off when the migration is finished. While it is off, the target shop cannot connect and cannot continue an import. |
| **Share the password key** | No | The target shop checks the old passwords with this key, so customers and employees keep their passwords. Switch it on when accounts must work with the old password. When it is off, customers and employees must use **Forgot your password** on the new shop. |
| **Read address** | filled in after installation | The address to paste in the target shop. **Copy** puts it in the clipboard. The address contains a secret token. Share it only with the target shop. |
| **Renew address** | a button | Creates a new token. The old address stops working at once, so nobody who has it can read the shop. The page shows **Address renewed. Copy it again.** Paste the new address in the target shop. |

Click **Save**. The page shows **Settings saved.** If the source shop is in maintenance mode, add the IP address of the target server to the maintenance IP list in **Shop Parameters**, **General**, **Maintenance**.

### 3.5 Source shop: Export package

![Export package](https://mypresta.eu/docs/images/docs/mymigration-source-export-package.webp)

Use a package when the target server cannot reach the source shop, for example a shop on a local computer or behind a firewall. A package is a zip file with the data and files of this shop. It is written in small steps, so it works for big shops.

**Data to transfer** works the same way as on the **Scope** tab of the target shop (chapter 3.11): **Whole shop**, groups, **Details** with single data types. **Export filters** are the same as well. Languages and currencies are always included.

Click **Create package**. The page shows **The package is being created.** and a progress bar. Keep the page open until it shows **The package is ready**.

![Ready package](https://mypresta.eu/docs/images/docs/mymigration-source-package-ready.webp)

| Element | What it does |
|---|---|
| **Download** | Downloads the zip. Upload it on the target shop in **Connection**, **Or use a package file**. |
| **Packages** | Every package you created, with **Date**, **Status**, **Records** and **Size**. |
| **Open** | Shows the progress or the result of that package. |
| **Delete** | Removes the package files from this server after the question **Delete the package?** |

If the Zip extension is missing, the module leaves the package as a folder on the server and shows **The package is a folder**. Copy that folder to the target server (for example by FTP) and enter its path on the target shop.

If you click **Create package** without any data, the page shows **Select at least one data type to transfer.**

### 3.6 Source shop: Plugins

![Plugins](https://mypresta.eu/docs/images/docs/mymigration-source-plugins.webp)

A plugin adds data that PrestaShop does not have by default, for example the data of a third-party module. The same plugin must be installed and switched on in both shops.

| Element | What it does |
|---|---|
| **Upload a plugin (.zip)** | Installs a plugin from a zip file. The module first warns that a plugin is PHP code that runs with the same rights as the shop. Install only plugins from MyPresta.eu or from a developer you trust, and make a backup first. |
| **Check the plugin catalog** | Downloads the list of plugins from MyPresta.eu. Plugins that can be installed appear under **Available to install** with an **Install** button. A newer version shows **Update**. Until the first check the page shows **The catalog has not been checked yet.** |
| **Transfer on** / **Transfer off** | Switches the data of the plugin on or off. On the source shop it means the data is exported. On the target shop it means the data is imported. |
| **Settings of the plugin** | Opens the settings of the plugin, when it has any. Otherwise it shows **This plugin has no settings.** |
| **Uninstall the plugin** | Removes the plugin files from this server. Data that earlier imports saved stays in the shop, but this plugin can no longer be used to roll back. |

All buttons work without reloading the page. The box **Do you need to migrate a non-standard set of data?** leads to **Contact us** when you need a plugin made for your data.

### 3.7 Target shop: Instructions

![Instructions on the target shop](https://mypresta.eu/docs/images/docs/mymigration-target-instructions.webp)

**Checklist for the target shop** shows **Role selected: target**, **Connect to the source**, **Match languages, currencies and shops**, **Choose the scope and options** and **Run the import**. Each step has a button that opens its tab. Green means done.

The page also lists:

- **What is transferred**: files travel with the records: product images and thumbnails, attachments, virtual product files, category, brand, supplier and store images, CMS images, customization uploads and customer service files.
- **Before you start**: make a full backup of the target shop, use the same module version on both shops, make sure the target server reaches the source, and leave enough disk space.
- **Not transferred**: themes, module files and data of other modules (unless a plugin handles them), secrets stored in the configuration (SMTP and payment passwords, API keys, shop domains). Customer and employee passwords are transferred. A customer whose e-mail already exists on the target is skipped, not replaced.
- **After the import**: check the errors and retry the failed records, clear the cache, rebuild the search index, regenerate thumbnails if you changed image sizes, download the redirects file, and switch the source API off.

### 3.8 Target shop: Connection

![Connection on the target shop](https://mypresta.eu/docs/images/docs/mymigration-target-connection.webp)

**Source shop** connects this shop to the source.

| Field | At the start | What it does |
|---|---|---|
| **Source address** | empty | Paste the address copied from the source shop (tab **Connection**). It must start with http:// or https://. |
| **Verify the SSL certificate** | Yes | Keep it on. Switch it off only when the source uses a self-signed or expired certificate and you trust the connection. |

Click **Connect**. The module reads the summary of the source: PrestaShop version, languages, currencies, shops and the number of records. The page shows **Connected.** and the green box **Connected: shop name**, with the PrestaShop version and **The data is ready to be imported.** Before the first connection the box says **Not connected**.

**Or use a package file** is the second way:

| Field | At the start | What it does |
|---|---|---|
| **Package file (zip)** | empty | The zip made on the source shop in **Export package**. Big files are sent in parts, so the PHP upload limit does not matter. When the upload ends, the page shows **Uploaded. Press Use this package.** |
| **Path on the server** | empty | Instead of uploading: the full path of a package zip or of an unpacked package folder that you put on this server (for example by FTP). |

Click **Use this package**. The page shows **Connected.** From now on the package is the source of the import.

### 3.9 Target shop: Mapping

![Mapping](https://mypresta.eu/docs/images/docs/mymigration-target-mapping.webp)

Mapping matches the languages, currencies and shops of the source with the ones that already exist here, so the import does not create duplicates. Items with the same ISO code are matched automatically and are not listed. When everything is matched, the page shows **Everything is matched**.

When something could not be matched, the form **Items to match** lists it:

| Field | At the start | What it does |
|---|---|---|
| **Languages** | **Create** | Choose an existing language of this shop, or **Create** to add the language during the import. |
| **Currencies** | **Create** | Choose an existing currency, or **Create** to add it. |
| **Shops**, **Method** | **Attach to an existing shop** | **Attach to an existing shop** writes the data of the source shop into the shop selected in **Target shop**. **Create a new shop** adds a new shop during the import. |
| **Domain**, **SSL domain**, **Path** | empty | Only for **Create a new shop**. Enter the domain only when you create a new shop. |

Click **Save**. The page shows **Mapping saved.** and opens **Scope**.

**All mappings** shows every pair for languages, currencies, shops, customer groups, order statuses, carriers, tax rule groups and employee profiles. **Matched** means an existing item of this shop is used. **Will be created** means the item is added during the import.

**Saved matches** controls the memory of the module. The module remembers which record of the source is which record of this shop. That is how it avoids duplicates and keeps relations, for example an order stays with its customer.

| Button | What it does |
|---|---|
| **Clear matches with existing records** | Forgets the matches with records that already existed here. Records created by earlier imports and their rollback are not affected. The next import matches them again. Use it when a record is missing or an import skipped something it should not. |
| **Clear all saved matches** | Forgets every match of this source, also with records created by earlier imports. Those imports can no longer be rolled back and the next import adds the records again, so duplicates are possible. Use it only to start over. |

After both buttons the page shows **Saved matches cleared.**

**Profiles without permissions** appears when employee profiles of this shop have no permissions, for example after an earlier rollback. Their employees cannot open the back office. **Copy permissions from the source** copies the permissions of the matching source profiles onto these empty profiles. Profiles that already have permissions and the administrator profile are not changed. The page shows **Permissions copied from the source to N profile(s).**

### 3.10 Target shop: Rules

![Rules](https://mypresta.eu/docs/images/docs/mymigration-target-rules.webp)

Rules change values while they are imported. They run on every record just before it is saved on this shop, in the order they are listed.

Click **Add a rule** and fill the row:

| Field | At the start | What it does |
|---|---|---|
| checkbox | ticked | The rule is used. Untick it to keep the rule but skip it. |
| **Data type** | - | Which data the rule changes, for example products or customers. |
| **Applies to** | **Column** | **Column** changes a field of the record. **Translated text** changes a text in every language, for example a product name. |
| **Field** | empty | The field name. The list suggests the fields of this shop for the chosen data type. |
| **Operation** | **Set to** | What to do with the value. |
| **Value** | empty | The value for the operation. |

| Operation | Value | Effect |
|---|---|---|
| **Set to** | **New value** | Replaces the value with the one you enter. |
| **Replace text** | **Find**, **Replace with** | Replaces a piece of text. |
| **Add before** | **Text** | Adds text in front, for example a prefix of the reference. |
| **Add after** | **Text** | Adds text at the end. |
| **Multiply by** | **Factor, e.g. 1.23** | Multiplies a number, for example a price. |
| **Round** | **Decimals, e.g. 2** | Rounds a number. |
| **Change value** | **old=new; old2=new2** | Changes listed values to other values. |
| **Skip the record if it matches** | **Regular expression** | Does not import a record whose value matches. Skip rules look at the original values. |

Click **Save rules**. The page shows **Rules saved.** The trash icon removes a rule. **Export rules** saves the rules to a file. **Import rules** reads such a file on another shop. A file without rules shows **This file does not contain rules.** A dry run shows examples of what each rule changes.

### 3.11 Target shop: Scope

The **Scope** tab decides what is transferred and starts the import. Until the shop is connected it shows **Connect the source shop first.**

#### 3.11.1 Checks before the import

![Checks and data to transfer](https://mypresta.eu/docs/images/docs/mymigration-target-scope-data.webp)

**Checks before the import** tests this server and the source: PHP version, memory limit, maximum execution time, cURL, Zip, writable folders (img, upload, download and the module data folder), free disk space compared with the data to transfer, database strict mode, PrestaShop versions, module version on the source, plugins on the source and the response time of the source. A green mark is fine, a yellow mark is a warning, a red mark blocks the import. **Check again** repeats the test. A failed check blocks the import. You can still run a dry run.

#### 3.11.2 Data to transfer

| Field | At the start | What it does |
|---|---|---|
| **Whole shop** | No | All shop data. Switch it off to choose groups. |
| **Catalog** | No | Products, categories, brands, features, attributes and images. |
| **Warehouses** | No | Stock levels, warehouses, locations and supply orders. |
| **Delivery** | No | Carriers, zones, countries and taxes. |
| **CMS** | No | Content categories, pages and their images. |
| **Customers** | No | Accounts, groups and addresses. |
| **Cart rules and prices** | No | Vouchers, specific prices and group discounts. |
| **Customization** | No | Product customization fields and customer entries. |
| **Orders** | No | Orders, statuses, credit slips and returns. |
| **Employees** | No | Back office accounts and permission profiles. |
| **Multistore** | No | Shop groups, shops and their URLs. |
| **Settings** | No | Configuration, SEO, contacts, modules and webservice. |
| **Modules** | No | Data of other modules installed on both shops: newsletter subscribers, product reviews and wishlists. |
| **Non-default features** | No | Data added by plugins. The same plugin must be installed on the source shop. This group appears when a plugin is switched on. |

**Details** opens a group, so you can tick single data types. **Selected data types** counts the ticked types. Languages and currencies are always transferred. Data types that another selected type needs are added automatically. Groups marked **Included** are required by **Orders**: an order refers to its customer, addresses, products, carriers and customization fields, so those groups are locked while **Orders** is on. Switch **Orders** off to choose them freely. If nothing is ticked, the import shows **Select at least one data type to transfer.**

#### 3.11.3 Settings of a group

The gear icon next to a group opens **Settings of this scope**. These options change how single data types are imported:

| Field | At the start | What it does |
|---|---|---|
| **Import as inactive** | No | Products, categories, CMS pages, cart rules, carriers, customer and employee accounts are created switched off, so you can check them before they are visible or usable. |
| **Passwords** | **Keep the old passwords** | Customers and employees. **Keep the old passwords** keeps the password hashes, so the old passwords keep working when the password key is shared. **Force a password reset** blocks the old passwords, so every person has to use **Forgot your password**. |
| **When the e-mail already exists here** | **Report an error and do not replace it** | Customers and employees. **Match it with the existing account** links the source account to the account of this shop. **Skip it silently** skips it without an error. |
| **Newsletter and offers consent** | **Keep the consent** | **Clear the consent** removes the consent, so customers have to agree again (GDPR). |
| **E-mail prefix** | empty | Added in front of every new customer e-mail, for example "test-" on a staging shop, so that no real person gets a message. Leave it empty to keep the e-mails. |
| **Skip deleted addresses** | Yes | Addresses that the customer or the shop removed (they stay in the database only for old orders) are not imported. |
| **Skip products without a reference** | No | Products with an empty reference are not imported. |
| **Only the cover image** | No | Only the cover of every product is imported. Faster and smaller. |
| **Skip expired prices** | Yes | Specific prices whose end date has passed are not imported. |
| **Quantities** | **Import the quantities** | **Set all quantities to zero** creates the stock with zero. |
| **Attach under category ID** | empty | Categories that sit directly under Home on the source shop are attached under this category. Leave it empty to attach them under Home. |
| **Skip expired cart rules** | Yes | Cart rules whose end date has passed are not imported. |
| **When the order reference is taken** | **Report an error and skip the order** | **Import it with a changed reference** imports the order with a modified reference. |
| **Create missing records** | Yes | Zones, countries, states and taxes. When off, only records that already exist here are matched. Nothing new is created, so the configuration of this shop stays as it is. |
| **Do not import SuperAdmin profiles** | Yes | The SuperAdmin profile of the source is matched with the SuperAdmin profile of this shop. It is never created, changed or overwritten. |
| **Do not import SuperAdmin employees** | Yes | Accounts with the SuperAdmin profile on the source are skipped, so no administrator is replaced or added by accident. The employee who runs the import is never changed. |
| **Never overwrite these settings** | a list of protected settings | One name per line, * stands for any text. These settings of this shop are never changed: mail server, shop e-mail, default language, currency and country, payment and API keys. |

Options marked **Protection** guard accounts and settings of this shop. Switching one of them off asks **Switch this protection off?** Click **Switch it off** only if you know the effect and have a backup.

#### 3.11.4 Non-default features

![Plugins on the Scope tab](https://mypresta.eu/docs/images/docs/mymigration-target-scope-plugins.webp)

This box lists the plugins of this shop and their state on the source shop, for example **Source shop: the plugin is installed**, **Source shop: another version of the plugin** or **Source shop: the plugin is NOT installed or not switched on, so there is nothing to import.** The buttons work as on the **Plugins** tab (chapter 3.6). Switching on a plugin that the source does not have asks first. You can click **Switch on anyway**, but nothing is transferred until the source shop has the plugin.

#### 3.11.5 Export filters

![Export filters](https://mypresta.eu/docs/images/docs/mymigration-target-scope-filters.webp)

Filters are applied on the source shop, so only matching records and their files are sent. Leave a filter empty to ignore it.

| Field | At the start | What it does |
|---|---|---|
| **Orders from** | empty | Only orders placed on or after this day. Credit slips, returns, customer service threads and stock movements of other orders are skipped too. |
| **Orders to** | empty | Only orders placed on or before this day. |
| **Only active products** | No | Skips disabled products together with their combinations, images, files and prices. |
| **Products changed since** | empty | Only products modified on or after this day. |
| **Only categories of the source shop** | none | Only products assigned to the ticked categories of the source shop are imported, together with their images, combinations and prices. Subcategories are included automatically. Orders and carts that point to skipped products are imported without that link. Use **Search categories**, **Expand all**, **Collapse all** and **Clear**. Leave it empty for all categories. |

#### 3.11.6 Options of the import

![Options of the import](https://mypresta.eu/docs/images/docs/mymigration-target-scope-options.webp)

**How rolling back works** reminds what a rollback can and cannot undo (chapter 3.12).

| Field | At the start | What it does |
|---|---|---|
| **Import only missing items** | No | Adds only what does not exist in this shop yet. Items that are already here (same reference, name, e-mail or order number) are matched and left untouched, and so are their images, combinations and addresses. **Overwrite existing records** is ignored in this mode. |
| **Create 301 redirects** | Yes | Old addresses of products, categories, CMS pages, brands and suppliers of the source shop are redirected to the new addresses in this shop, so search engines and old links keep working. Redirects are created at the end of the import and removed by a rollback. |
| **Back up first** | Yes | Before the first record is imported, the tables this import will touch are saved to a file, and every file the import overwrites is copied aside. A rollback puts the files back, and you can download the backup from **History**. It adds time and disk space on big shops. A full backup of the whole shop is still the safest. |
| **Skip IDs that already exist** | No | For every element the import checks whether this shop already has an element with the same ID. If it does, that element is not imported and the existing one stands in for it in the relations. Useful when you move data in several rounds and want to keep the numbering. |
| **Preserve original IDs** | No | Keeps the IDs of the source shop (products, customers, orders, categories and so on), for example when you move a shop and the numbering matters. Works best on an empty shop. When an ID is already taken, the record gets a new ID and the import logs it. Languages, currencies, shops, the root and home categories and matched items keep the IDs of this shop. |
| **Overwrite existing records** | No | When off, records that already exist on this shop are kept and skipped. When on, they are replaced with the source data. A rollback can restore the previous values, but not overwritten files. |
| **Batch size** | 20 records | Records per request (1-100). Lower it on a slow server. Images and files always use smaller batches. |

**Run a dry run** shows what would be created, matched, skipped or in conflict, and changes nothing. **Start import** starts the real import and opens the **Import** tab. When a check failed, the page shows **Some checks failed. Fix them (see the checks above the options) or run a dry run first.**

### 3.12 Target shop: Import

![Import and its report](https://mypresta.eu/docs/images/docs/mymigration-target-import.webp)

The **Import** tab shows the job: **Dry run** or **Import**, the status, the progress bar and **Import plan** with every data type in the order it is imported. **required by** shows why a type was added. A warning sign with a number means problems in that type. Click it to see them.

| Button | What it does |
|---|---|
| **Pause** / **Resume** | Stops and continues the job. If the page closes or the connection is lost, the page shows **Connection with the back office was lost. Resume the import.** Open the tab again and click **Resume**. |
| **Roll back** | Opens **Roll back this import?** with the list **Will be deleted (created by this import)** and **Will be restored to the state before the import**. Click **Roll back** to confirm. A progress bar shows the work and ends with **Rollback finished**. |
| **Continue rollback** | Appears when a rollback was interrupted. It continues it. |
| **Retry failed records** | Sends again only the records that ended with an error. When there are none, the page shows **There are no failed records to retry.** |

**Errors** lists the problems with the data type and the reason, for example that an e-mail address already exists in this shop. **ID notices** lists records that could not keep their original ID because it was already used. Relations were kept.

How a rollback works:

- It deletes the records that the import created.
- Records that the import changed or removed in existing data (possible when **Overwrite existing records** is on) are put back as they were before.
- Records that existed before and were not touched, and data you added after the import, stay as they are.
- A record that something outside the import depends on (for example a product used by an order you received later) is kept and logged.
- Overwritten files (for example images) are not restored by a rollback. **Back up first** saves them, and **Restore backup** puts them back.

After the job the report appears: **Dry run report** or **Import report**, with **Duration** and the tiles **Records processed**, **Created** (**Would be created**), **Matched with existing** (**Would be matched**), **Updated**, **Skipped** (**Would be skipped**), **Conflicts** and **Errors**. Each group has a table per data type.

| Element | What it does |
|---|---|
| **Start the real import with these settings** | After a dry run, starts the real import with the same data and options. |
| **Redirects (CSV)** | Downloads the list of old and new addresses. |
| **301 redirects** | Shows how many redirects are **Active** or **Switched off**. **Switch off** and **Switch on** change it. The links .htaccess and nginx download the redirects as server rules. |
| **Examples of values changed by your rules** | Shows a few values before and after each rule. |
| **Verification** | **Run verification** compares the number of records and their values with the source, and looks for orders without a customer, missing images and files, and products without a category. The result is **All checks passed**, **Needs a look** or **Problems found**. **Run again** repeats it. |
| **New import** | Opens **Scope** for the next import. |

### 3.13 Target shop: History

![History](https://mypresta.eu/docs/images/docs/mymigration-target-history.webp)

**Import history** lists every import, newest first, with **Date**, **Source**, **Status**, **Records**, **Errors**, **Duration** and **Actions**. A dry run is marked **Dry run**. The list also shows **Original IDs preserved** and **Export filters used** when they were used. With no imports the page shows **No imports yet**.

| Action | What it does |
|---|---|
| **View report** | Shows the report of that import, as on the **Import** tab. |
| **Roll back** | Rolls the import back, with the same list and question as on the **Import** tab. |
| **Backup** | Downloads the backup of this import (made with **Back up first**). |
| **Restore backup** | Opens **Restore the shop from the backup?** with the list of tables. These tables are put back as they were before the import. Everything added or changed in them after the import (for example new orders or customers) is lost, and the records of this import are removed. Overwritten files are put back. This cannot be undone. Click **Restore**. The work ends with **Restore finished**. |
| **Delete** | Asks **Remove from the history?** The entry is removed and the import can no longer be rolled back. The imported data stays in the shop. The page shows **Removed from the history.** A running import cannot be removed. |

Statuses: **Running**, **Paused**, **Completed**, **Failed**, **Rolling back**, **Rolled back**.

### 3.14 Updates

![Updates](https://mypresta.eu/docs/images/docs/mymigration-updates.webp)

**Updates** checks MyPresta.eu for a newer version of the module. **Automatic Notifications** switches the notice about a new version in the back office on or off. Click **Save** to keep it. **Check Now** checks immediately and shows **Module is up to date!** or **New version available!** The check only reports the version. You download and install the new package yourself.

## 4. Front office

My Migration does not show anything to customers on the product, cart or account pages.

After an import with **Create 301 redirects**, a customer or a search engine that opens an old address of the source shop (a product, category, CMS page, brand or supplier) is sent to the new page in this shop. You can switch these redirects off and on per import in the report.

When the password key was shared and **Passwords** is set to **Keep the old passwords**, customers and employees log in with their old password. At the first successful login the shop saves the password again in its own format. With **Force a password reset**, they use **Forgot your password**.

The **Read address** of the source shop is meant only for the target shop. Opening it in a browser shows a short technical answer:

| What you see | What to do |
|---|---|
| **The migration API is disabled.** | Switch **Read API** on in **Connection** on the source shop and click **Save**. |
| **Invalid token.** | The address is incomplete or was renewed. Copy it again from the source shop. |
| **The password key is not shared.** | Switch **Share the password key** on in the source shop if accounts must keep their passwords. |

## 5. Problems

**The target shop shows "Paste the full address with the token, starting with http:// or https://."**
The address field is empty or incomplete. Copy the whole **Read address** with **Copy** on the source shop and paste it again.

**"Could not connect to the source" after Connect.**
The target server cannot reach the source. Check that **Read API** is on, that the address is complete, and that the source is not blocked by maintenance mode, a firewall or HTTP authentication. In maintenance mode add the IP of the target server to the maintenance IP list of the source shop. If the servers cannot reach each other at all, use **Export package** and **Or use a package file**.

**A self-signed or expired certificate on the source.**
Switch **Verify the SSL certificate** off on the target shop only when you trust the connection.

**"Some checks failed. Fix them (see the checks above the options) or run a dry run first."**
A red check on the **Scope** tab blocks the import. Make the listed folders writable, free disk space, or ask the host for cURL. Then click **Check again**.

**"The zip extension is missing on this server. Unpack the package and enter the folder."**
Unpack the package on your computer, upload the folder by FTP and enter its path in **Path on the server**.

**"This is not a My Migration package (manifest.json is missing)."** or **"The file is not a valid zip package."**
The file is not a package from **Export package**, or it was damaged during the transfer. Download it again on the source shop.

**"The package contains unsafe paths."**
The zip contains paths that point outside the package folder. Create a new package on the source shop.

**The import stops and shows "Connection with the back office was lost. Resume the import."**
The tab was closed, the computer went to sleep or the session expired. Open **Import** and click **Resume**.

**Customers are reported with "The address ... already exists in this shop. The account was not replaced."**
An account with that e-mail exists on the target shop. Set **When the e-mail already exists here** to **Match it with the existing account** or **Skip it silently** in the settings of **Customers** and import again, or leave the existing account as it is.

**An import skips a record that should be imported, or a record is missing.**
The module still remembers an old match. Open **Mapping** and click **Clear matches with existing records**, then run the import again.

**Employees cannot open the back office after a rollback.**
Their profile lost its permissions. Open **Mapping** and use **Copy permissions from the source** under **Profiles without permissions**.

**Images are missing after the import.**
Check the **Errors** list and the **Verification** result, then click **Retry failed records**. Regenerate the thumbnails in **Design**, **Image settings** if the image sizes differ between the shops.

**Old links show a 404 page after the import.**
Check in the report that **301 redirects** are **Active** and that the module is switched on. Redirects exist only for imports that had **Create 301 redirects** on.

**"Select at least one data type to transfer."**
Switch on **Whole shop**, a group, or tick at least one data type in **Details**.

**"This import cannot be removed while it is running."**
Pause the import or wait until it ends, then click **Delete**.

**A plugin shows "Source shop: the plugin is NOT installed or not switched on, so there is nothing to import."**
Install the same plugin on the source shop in **Plugins**, switch **Transfer on**, then reconnect in **Connection**.

## 6. For developers

### 6.1 Overview

Main class `Mymigration` in `mymigration.php`, version `1.4.0`, list name **My Migration**, author `MyPresta`, tab `administration`, `ps_versions_compliancy` `1.7.0.0` to `9.99.99`, `need_instance` 0, `bootstrap` true.

The configuration page (`getContent`) is rendered by `MymigrationAdminBo`. The role is stored in `MYMIGRATION_ROLE` (`source` / `target`). The source exposes the front controller `api`, guarded by a token. The target reads it with `MymigrationClient` (cURL, fallback stream) through `MymigrationSourceFactory`, or reads a package folder with `MymigrationPackageSource`. Jobs (`MymigrationJob`) run in steps called by AJAX from `admin.js` to the `AdminMymigration` controller. `MymigrationImporter` writes records, `MymigrationMap` keeps the source ID to target ID map, `MymigrationSchema::write` keeps the undo journal for rollback.

### 6.2 Files

```
mymigration.php                      main class, install, uninstall, hook, renderTemplate()
config.xml                           module metadata
classes/bootstrap.php                class loader
classes/Admin/MymigrationAdminBo.php all back office tabs, forms, AJAX handlers, help texts
classes/Job/MymigrationJob.php       jobs, steps, pause, resume, rollback, restore
classes/Transfer/MymigrationExporter.php   reads data on the source (API and package)
classes/Transfer/MymigrationImporter.php   writes data on the target
classes/Transfer/MymigrationPlanner.php     dry run plan
classes/Plan/MymigrationCatalog.php  definition of every data type (table, pk, lang, shop, files)
classes/Plan/MymigrationGraph.php    dependency expansion
classes/Plan/MymigrationPreflight.php     checks before the import
classes/Plan/MymigrationScopeOptions.php  per-type options (passwords, inactive, ...)
classes/Map/MymigrationMap.php       source to target ID map
classes/Rules/MymigrationRules.php   transformation rules
classes/Security/MymigrationToken.php     API token and read address
classes/Security/MymigrationPasswordBridge.php  checks old password hashes
classes/Source/*.php                 API source, package source, factory
classes/Http/MymigrationClient.php   HTTP client
classes/Util/MymigrationBackup.php   table backup and restore
classes/Util/MymigrationPackage.php  export package writer
classes/Util/MymigrationRedirects.php     301 redirects
classes/Util/MymigrationVerifier.php      verification after the import
classes/Util/MymigrationFiles.php    file copies, overwritten file backup, folder guards
classes/Util/MymigrationImageSets.php     image types and thumbnails
classes/Plugin/MymigrationPlugins.php     plugin manager and catalog feed
classes/Plugin/MymigrationPluginBase.php  base class of plugins
controllers/admin/AdminMymigrationController.php  AJAX: steps, uploads, downloads, plugins
controllers/front/api.php            read API of the source shop
override/classes/Customer.php, Employee.php   login with old password hashes
sql/install.sql, sql/uninstall.sql   tables
upgrade/upgrade-1.1.0.php ... 1.4.0  upgrades
views/templates/admin/*.tpl          tabs and fields
views/js/admin.js, views/css/admin.css    back office scripts and styles
lib/UpdatesChecker.php               MyPresta update check
translations/*.php                   translations
```

### 6.3 Controllers

- `AdminMymigration` (`AdminMymigrationController`): hidden tab (`id_parent` -1), name **My Migration**, created on install and deleted on uninstall. It serves AJAX actions of the jobs (step, pause, resume, verify, rollback preview, rollback step, restore preview, restore step, columns, step log), chunked package upload (`packageChunk`), plugin actions (`plugin`, with the `box` action that returns the refreshed plugin list) and downloads (`downloadPackage`, backup, redirects with `format` `csv`, `htaccess` or `nginx`).
- `api` (front, `index.php?fc=module&module=mymigration&controller=api&token=...`): parameter `action` = `manifest`, `key`, `urls`, `aggregates`, `bytes`, `counts`, `export` (`entity`, `offset`, `limit`, `ids`), `file` (`type`, `id`, `index`); `filters` as JSON. Answers JSON with `X-Robots-Tag: noindex`. 403 when `MYMIGRATION_API_ENABLED` is 0 or when `key` is asked and `MYMIGRATION_EXPOSE_KEY` is 0, 401 for a wrong token, 404 for an unknown entity, file or action, 500 with the message for exceptions.
- The tabs of the configuration page are selected with `mm_tab` (`role`, `home`, `api`, `package`, `plugins`, `connect`, `map`, `rules`, `scope`, `run`, `history`, `updates`). `id_job` selects a job, `view` a report in history, `recheck=1` repeats the checks.

### 6.4 Hooks

- `actionDispatcherBefore`: in the front office, `MymigrationRedirects::handle()` sends the 301 redirects stored for the current path. It does nothing in the back office.

The module exposes no hooks of its own. It has no `enable()` or `disable()` methods. Plugins extend it through `MymigrationPluginBase` methods: `exportItem`, `skip`, `prepareItem`, `importItem`, `afterImport`, `onInstall`, `onUninstall`.

### 6.5 Overrides

- `Customer::getByEmail()` and `Employee::getByEmail()`: when the normal check fails, the password is verified with `MymigrationPasswordBridge` against the old cookie key of the source (`MYMIGRATION_SOURCE_COOKIE_KEY`). On success the hash is saved again in the format of this shop. Active only when the module is enabled.

### 6.6 Database

| Table | Contents |
|---|---|
| `mymigration_job` | `id_job`, `status`, `source_key`, `entities`, `maps`, `options`, `stats`, `kind` (`import`, `dry`, `export`), `phase`, `cursor_entity`, `cursor_offset`, `total_units`, `done_units`, `error_count`, lock fields, `message`, dates. |
| `mymigration_map` | `source_key`, `entity`, `source_id`, `target_id`, `created` (1 = created by an import, 0 = matched with an existing record), `id_job`, `note`. Unique on `source_key`, `entity`, `source_id`. |
| `mymigration_undo` | Rollback journal: `id_job`, `kind`, `tbl`, `data` (previous row). |
| `mymigration_redirect` | `id_job`, `source_path`, `path_hash` (unique), `target_path`, `code` 301, `active`. |
| `mymigration_log` | `id_job`, `level`, `entity`, `source_id`, `message`, `date_add`. |

Uninstall drops all five tables. Missing columns of older versions are added by `ensureSchema()` when the configuration page is opened. Files are kept in `modules/mymigration/var/` (`backups/`, `packages/`, `packages-in/`, `uploads/`, `manifest.json`) and plugins in `var/mymigration/plugins/` of the shop root. Every data folder gets an `index.php` and, where Apache reads it, a deny `.htaccess`. Uninstall deletes only `var/manifest.json`.

### 6.7 Keys and translations

| Key | Default | Meaning |
|---|---|---|
| `MYMIGRATION_ROLE` | not set | `source` or `target`. |
| `MYMIGRATION_API_ENABLED` | 0 | Read API on the source. |
| `MYMIGRATION_EXPOSE_KEY` | 0 | Share the password key. |
| `MYMIGRATION_TOKEN`, `MYMIGRATION_TOKEN_HASH` | generated on install | API token and its hash. |
| `MYMIGRATION_SOURCE_URL` | not set | Read address, or `package:` with the folder path. |
| `MYMIGRATION_SOURCE_COOKIE_KEY` | not set | Password key read from the source. |
| `MYMIGRATION_SSL_VERIFY` | 1 when missing | Verify the SSL certificate. |
| `MYMIGRATION_BATCH` | 20 | Batch size. |
| `MYMIGRATION_OVERWRITE` | 0 | Overwrite existing records. |
| `MYMIGRATION_MAPS` | not set | Saved mapping (JSON). |
| `MYMIGRATION_RULES` | not set | Transformation rules (JSON). Not removed by uninstall. |
| `MYMIGRATION_PREFLIGHT` | not set | Cache of the checks. Not removed by uninstall. |
| `MYMIGRATION_REDIRECTS` | not set | Redirect state. |
| `MYMIGRATION_PLUGINS`, `MYMIGRATION_PLUGIN_FEED` | not set | Plugin settings and catalog cache (12 hours). |
| `MYMIGRATION_GUARD` | not set | Module version for which the folder guard ran. |
| `mypresta_updates` | 1 | Update notifications. Not removed by uninstall. |

Changing the role deletes `MYMIGRATION_SOURCE_URL`, `MYMIGRATION_SOURCE_COOKIE_KEY`, `MYMIGRATION_MAPS` and `var/manifest.json`.

Translations are in `translations/{iso}.php` (cs, de, en, es, fr, it, nl, pl, pt, ro, sk, sv). To add a language, create `translations/{iso}.php` or translate the module in **International**, **Translations**. Field descriptions are in `MymigrationAdminBo` (`desc` of HelperForm, `helpDoc()`, `sectionBrief()`, `clientStrings()`) and in `MymigrationScopeOptions::definitions()`. Plugin names and descriptions come from the plugin and from the catalog feed.

### 6.8 Extending

The front office has no templates, so there is nothing to override in the theme. New data types are added with plugins: a folder with `plugin.json` (scopes with `name`, `table`, `pk`, `requires`, `recommends`, `link`, `fk`, `lang`, `shop`, `files`, and settings) and a class `MymigrationPlugin_<slug>` that extends `MymigrationPluginBase`. Install it on both shops from a zip or from the catalog feed. The back office templates are rendered by file path through `renderTemplate()`, which works in every PrestaShop version from 1.7.0.

## 7. Help

Module page: [https://mypresta.eu/contact.html](https://mypresta.eu/contact.html)

To ask about this module, sign in to your customer account on [mypresta.eu](https://mypresta.eu), open the contact form and choose the topic **Support for paid modules**. The form says that login is required for that topic. After you sign in, choose this module from your purchase history.
