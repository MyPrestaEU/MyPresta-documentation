---
title: Bulk Product Features Editor - documentation and user manual
sidebar:
  label: Bulk Product Features Editor - documentation and user manual
description: Configuration and troubleshooting manual for shops that already have Bulk Product Features Editor.
---

> ⚠️ **Notice:** This is the official documentation for the PrestaShop module.
> - 🛒 **You can find the full commercial specification, changelog, and purchase options on the official product page at MyPresta.eu:** [Buy Bulk Product Features Editor Module on MyPresta.eu](https://mypresta.eu/modules/administration-tools/bulk-product-features-editor.html)
> - 🌐 **Official online documentation hub:** [Read interactive documentation on MyPresta.eu](https://mypresta.eu/docs/back-office-tools/bulk-product-features-editor/)
>
> ---


## 1. Requirements

This module runs inside PrestaShop and helps you bulk edit product features without external tools.

- PrestaShop 1.7.6.0 through PrestaShop 9. PrestaShop 1.7, PrestaShop 8 and PrestaShop 9 use this same package and the same back-office screens.
- PHP version required by the installed PrestaShop release, with standard JSON support and the database extension used by PrestaShop.
- cURL (or remote URL access enabled on the server) is used only on the **Updates** tab when checking whether a newer module release exists.
- No other module is required.
- No external account or API key is required.

Large catalogs are processed in sequential AJAX batches of 100 products per request, so a mass edit across thousands of products finishes without hitting PHP execution time limits. Leave the **Run** page open until the progress bar reaches 100%.

## 2. Installation

1. In the back office open **Modules**, then **Module Manager**.
2. Upload the module zip and click **Install**.
3. Find the module in **Module Manager** and click **Configure**. The page opens on the **Operation** tab. The top navigation bar also shows **Products**, **Run**, **History** and **Updates**.
4. The module does not add a separate entry to the left PrestaShop menu. You always open it from **Modules**, **Module Manager**, **Configure**.
5. Installation does not clear the shop cache. After each completed bulk run or undo run, the module clears the Smarty cache automatically.

To disable the module temporarily, use the disable option in **Module Manager**. Your saved option sets, product condition templates and run history stay in the database and work again when you re-enable the module.

To remove the module, click **Uninstall** and confirm. Uninstalling removes the module's own run history, saved option sets, condition templates and configuration settings. Product features already written to your catalog stay intact on every product. Reinstalling starts with empty history and empty template lists.

## 3. Configuration and daily work

The workflow follows three steps across the top menu, followed by run history:

1. On **Operation**, choose what changes to apply: add feature values (or create a new multilingual feature), replace existing feature values, or remove whole features, specific values or all features. You can combine all three actions in one run.
2. On **Products**, build a product condition tree to select which items should change, or leave the tree empty to target the entire shop catalog.
3. On **Run**, review the summary, run a dry preview or test an individual product without writing anything, and then start the batch run.
4. On **History**, inspect the last 50 runs and click **Undo** on any completed run to restore the previous feature values product by product.

Open **Modules**, **Module Manager**, find the module and click **Configure**. The text bar below the module navigation explains the active step.

### 3.1. Operation

![Saved option sets](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-saved-sets.webp)

The **Operation** tab lets you save reusable feature setups and choose one or more actions for the current run. When multiple actions are combined in one run, the module applies removal first, then addition, and finally replacement, so newly added or replaced values are never removed in the same run.

![Action tiles](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-tiles.webp)

Click any action tile (**Add features**, **Replace features**, **Remove features**) to select it. Its settings panel opens directly below the tile.

![Add features settings](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-add.webp)

![Add new feature](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-new-feature.webp)

![Replace features settings](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-replace.webp)

![Remove features settings](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-remove.webp)

| Field | At the start | What it does |
|---|---|---|
| **Saved option sets** | Empty list | Lists your saved action sets with creation and change dates. Use **Load** to populate the form, **Rename** to change the internal name, **Update** to save current settings into that set, or **Delete** to remove it. |
| **Internal name** | Empty | Label used to store the current actions as a template via **Save as template**. Shown only inside the back office. |
| **Add features** | Unchecked | Adds chosen feature values, or a new multilingual feature with its values, to matching products. Use **Add another entry** to combine multiple value sets with independent conflict rules. |
| **Feature values** | Empty | Search by feature name or value to assign existing values to products. Chosen values appear as removable chips below the field. |
| **If the product already has this feature with another value** | Replace it with the new values | **Replace it with the new values** overwrites the product's existing value for that feature. **Keep its current value** leaves products with an existing value unchanged. |
| **Add new feature** | Hidden | Opens a block where you enter a new feature name and one or more values in every active shop language. Any language left empty uses the default shop language. Use **Add new feature value** to add more values and **Remove new feature** to clear the block. |
| **Replace features** | Unchecked | Removes chosen values in **Values to take off** and assigns **New values to put on** in one step. Supports multiple swap entries via **Add another entry** and creating a new feature as the replacement target. |
| **If the product does not have the values to take off** | Add the new values | **Add the new values** assigns the new values to products that lack the old value. **Do nothing** skips products without the old value. |
| **Remove features** | Unchecked | Removes whole features, selected values, or all features from matching products. |
| **Remove all features from the products** | Unchecked | When ticked, every feature is removed from matching products and the **Whole features** and **Only these feature values** pickers stop applying. |
| **Whole features** | Empty | Removes every value belonging to the chosen features from matching products. |
| **Only these feature values** | Empty | Removes only the selected values while leaving other values on the product intact. |
| **Save and continue** | Button | Saves the Operation step and moves directly to **Products** when the action settings are complete. |

### 3.2. Products

![Product conditions](https://mypresta.eu/docs/images/docs/massfeaturespro-products-conditions.webp)

The **Products** tab controls which products receive the feature changes. You can combine conditions in nested AND/OR groups up to 6 levels deep (up to 200 conditions total), drag items to reorder them, inspect the plain-words summary in **Products match when**, edit the raw structure via **Edit as JSON**, and store unlimited reusable filters in **Condition templates**. Leaving the builder empty selects every product in the shop.

| Field | At the start | What it does |
|---|---|---|
| **Add condition** | Button | Appends a new condition row to the group. Choose a field, an operator and a value. |
| **Add group** | Button | Creates a nested group of conditions that can be combined with **AND** or **OR** connectors. |
| **Condition fields** | Price (tax excl.) | Supports 11 fields: **Price (tax excl.)** (lt, lte, eq, gte, gt, neq, between), **Virtual product**, **Active product**, **Product feature** (has, not_has), **Feature value** (in, not_in), **Product tag** (has, not_has), **Product attribute** (in, not_in), **Categories** (in, not_in), **Manufacturers** (in, not_in), **Suppliers** (in, not_in) and **Selected products** (in, not_in). |
| **Products match when** | No conditions | Plain-words preview of the full condition tree so you can confirm the filter logic before touching any products. |
| **Edit as JSON** | Collapsed | Opens a textarea holding the raw JSON condition tree so you can copy, paste or adjust rules directly while keeping the preview in sync. |
| **Condition templates** | Empty list | Save unlimited product condition sets using **Template name** and **Save as template**. Each row provides **Load**, **Rename**, **Update** and **Delete**. |
| **Only active products** | On | When enabled, disabled products are always excluded regardless of the condition tree. Turn off to include disabled products as well. |
| **Save and continue** | Button | Saves the product conditions and moves to the **Run** tab. |

### 3.3. Run

![Run preview](https://mypresta.eu/docs/images/docs/massfeaturespro-run-preview.webp)

The **Run** tab summarizes the saved plan, checks readiness, lets you run a dry-run preview without modifying the database, lets you inspect any single product, and starts batch execution.

![Check a specific product](https://mypresta.eu/docs/images/docs/massfeaturespro-run-check-product.webp)

| Element | At the start | What it does |
|---|---|---|
| **Summary** | Saved plan | Lists every saved action in order, the product condition summary and the **Only active products** setting. |
| **Before you run** | 4 status checks | Confirms that actions are complete, products are configured, at least one product matches and no other run is currently active. **Run** stays disabled until all four items are green. |
| **Preview (dry run)** | Button | Evaluates all matching products without writing anything. Displays counters for **Matching products**, **Will be changed** and **Already right**, plus a table of the first 10 product diffs. |
| **Check the result for a specific product** | Empty list | Search for any product by name or reference to see the exact feature changes the saved actions would apply to it. Product conditions are not checked here and nothing is written. |
| **Run** | Button | Opens a confirmation modal summarizing the planned changes. Clicking **Run now** starts batch execution (100 products per request) with a live progress bar, elapsed time and changed/skipped counters. |

### 3.4. History

![History and Undo](https://mypresta.eu/docs/images/docs/massfeaturespro-history-undo.webp)

The **History** tab lists the last 50 runs newest first. Before modifying any product features in the shop, the module records each product's previous feature values in its history. If saving that undo record fails, no changes are written for that batch.

| Column / Action | What it shows or does |
|---|---|
| **# / Date / Operation / Feature and value** | Run identifier, start timestamp, action type and a readable summary of the applied feature changes. |
| **Products / Changed** | Total matched products and how many products were actually updated (products already matching the target state are skipped). |
| **Status** | Current state of the run: running, finished, failed, reverting or undone. |
| **Report** | Opens the run report card on the **Run** tab showing the final **Changed** and **Skipped** counters and any error message. |
| **Undo** | Available on finished or failed runs that recorded changed items. After confirmation, removes feature values added by that run and restores replaced or removed values batch by batch. Changes made manually to those products after the run are not overwritten. |

### 3.5. Updates

![Module updates](https://mypresta.eu/docs/images/docs/massfeaturespro-updates.webp)

| Field | At the start | What it does |
|---|---|---|
| **Manual Check** | Button | Click **Check Now** to check whether a newer module release is available. |
| **Automatic Notifications** | Enabled | Enables or disables periodic update checks in the back office. Click **Save** to store changes. |
| **Product Page** | Link | Opens the module page. |

## 4. Storefront

The module does not register any storefront hooks and does not render any custom block or template on the storefront. Updated product features are stored directly in PrestaShop's standard product feature tables, so product sheets and layered navigation filters display them immediately after a run finishes. No storefront screenshot is included because the module adds no storefront interface of its own.

## 5. Troubleshooting

- **"The actions are not complete. Finish the Operation step."** - No action tile is selected, or an active entry has no chosen values and no valid new feature name/value. Open **Operation**, complete the entry and click **Save and continue**.
- **"No products match the conditions."** - Your filter tree on **Products** (or the **Only active products** toggle) excludes every product in the shop. Open **Products**, simplify or adjust the conditions, check **Products match when**, and click **Save and continue**.
- **"Another run is in progress. Wait until it finishes."** - Only one bulk run or undo can run at a time to protect catalog integrity. Wait for the active job to finish. If a previous browser tab was closed mid-run, the lock clears automatically after 15 minutes without progress and marks the stalled run as failed.
- **"Your session has expired. Reload the page and try again."** - The back-office security token expired while the tab stayed open. Reload the configuration page and repeat the action.
- **"Could not save the undo information. Nothing was changed for this batch."** - The database write to the history items table failed, so the module stopped before modifying product features. Check database permissions and free disk space, then retry.
- **"There are no features yet."** - The shop catalog has no features defined. Either click **Open Features** to create them in the PrestaShop catalog, or use **Add new feature** inside **Add features** to create a feature during the run.
- **Updated features do not appear on the storefront immediately** - The module clears Smarty cache at the end of a run, but if your shop uses an external full-page cache or faceted search index, clear that cache or rebuild the layered navigation index.

## 6. For developers

### 6.1. Overview

- Main class: `Massfeaturespro` (`massfeaturespro.php`, 245 lines)
- Technical name: `massfeaturespro`
- Version: `1.0.0`
- Tab: `administration`
- Author: `MyPresta.eu`
- Compatibility: `ps_versions_compliancy = array('min' => '1.7.6.0', 'max' => '9.99.99')`
- Data flow: `MassfeatureproAdminBo` saves the active plan JSON to `MASSFEATURESPRO_PLAN`; `MassfeatureproConditions` translates the condition tree into SQL product IDs; `MassfeatureproEngine::evaluate()` computes per-product feature diffs in memory (`remove` -> `add` -> `replace`); `MassfeatureproEngine::apply()` writes undo snapshots into `massfeaturespro_history_item` first and then updates `feature_product`; `MassfeatureproHistory` drives 100-product AJAX forward and revert batches.

### 6.2. Files

- `massfeaturespro.php` - main module class, install/uninstall, `ensureSchema()`, `getContent()` routing.
- `classes/MassfeatureproAdminBo.php` - back-office shell, 5 tabs, HelperForm builder, template rendering and help drawer.
- `classes/MassfeatureproAjax.php` - AJAX dispatcher with admin token check and 12 `mfp_action` handlers.
- `classes/MassfeatureproConditions.php` - condition tree sanitizer, 11 field definitions, SQL query builder and catalog lookup.
- `classes/MassfeatureproEngine.php` - pure state evaluator (`evaluate()`), batch writer (`apply()`), `preview()` and `checkProduct()`.
- `classes/MassfeatureproHistory.php` - run lifecycle, single-run lock (`STALE_SECONDS = 900`), `forwardBatch()` and `revertBatch()`.
- `classes/MassfeatureproI18n.php` - translation helper accessing the active module instance.
- `classes/MassfeatureproPlan.php` - plan defaults, POST parser (`operationsFromPost()`), validation and human-readable summaries.
- `classes/MassfeatureproTemplates.php` / `MassfeatureproTemplateList.php` - CRUD and HelperList for saved condition templates.
- `classes/MassfeatureproOpTemplates.php` / `MassfeatureproOpTemplateList.php` - CRUD and HelperList for saved Operation option sets.
- `lib/searchTool/searchTool.php` - AJAX search provider for products, categories, manufacturers, suppliers, features and feature values.
- `lib/UpdatesChecker.php` - `massfeaturesproUpdate` update-check helper.
- `views/templates/admin/*.tpl` - Smarty templates for the shell (`tabs.tpl`), 5 tabs (`tab_*.tpl`), action tiles/panels (`op_*.tpl`) and condition builder (`conditionBuilder.tpl`).
- `views/js/*.js` & `views/css/*.css` - back-office interaction, condition builder, option templates, single-product check and styling.

### 6.3. Controllers

No standalone admin or front controllers are registered. All screens run through `AdminModules&configure=massfeaturespro`:

- Tab routing parameter: `mfp_tab` (`operation`, `products`, `run`, `history`, `updates`).
- Post-save query parameters: `mfp_saved`, `mfp_report`.
- AJAX entry: `ajax=1&mfp_action=<action>` requiring `token` or `_token` (returns HTTP `403` when missing, `400` on unknown action). Supported actions: `start`, `batch`, `revert_start`, `product_check`, `op_template_list`, `op_template_save`, `op_template_load`, `op_template_delete`, `template_list`, `template_get`, `template_save`, `template_delete`.
- Search AJAX entry: `ajax=1&searchType=<type>&q=<term>` served by `searchToolmassfeaturespro`.

### 6.4. Hooks

No hooks are registered during `install()`. The module exposes no custom hooks and does not override `enable()` or `disable()`.

### 6.5. Overrides

The module contains no class or controller overrides.

### 6.6. Database

| Table | Contents |
|---|---|
| `massfeaturespro_history` | Run metadata: `id_history`, `date_add`, `date_upd`, `id_employee`, `operation`, `id_feature`, `feature_name`, `value`, `params`, `product_ids`, `total`, `processed`, `changed`, `skipped`, `status`, `message`. |
| `massfeaturespro_history_item` | Per-product, per-feature undo log: `id_item`, `id_history`, `id_product`, `id_feature`, `action`, `old_values`, `new_values`. |
| `massfeaturespro_template` | Saved product condition trees: `id_template`, `name`, `conditions`, `date_add`, `date_upd`. |
| `massfeaturespro_op_template` | Saved Operation option sets: `id_template`, `name`, `operations`, `date_add`, `date_upd`. |

`ensureSchema()` runs on install and on the first `getContent()` call whenever `MASSFEATURESPRO_SCHEMA` differs from `Massfeaturespro::SCHEMA_VERSION` (`2`), adding missing columns (`changed`, `skipped`, `new_values`) automatically. `uninstall()` drops all four tables.

### 6.7. Configuration keys and translations

- `MASSFEATURESPRO_PLAN` - JSON of the current Operation and Products plan (default from `MassfeatureproPlan::defaults()`, deleted on uninstall).
- `MASSFEATURESPRO_SCHEMA` - stored schema version (`2`, deleted on uninstall).
- `update_massfeaturespro`, `updatev_massfeaturespro` - update checker timestamps/version (deleted on uninstall).
- `mypresta_updates` - global automatic update notification flag (default `1`, kept on uninstall).
- Translations live in `translations/{iso}.php` (packaged with `en.php` and `pl.php`). UI strings pass through `$this->l(...)` and Smarty `{l s='...' mod='massfeaturespro'}`; JavaScript strings are passed via JSON `data-i18n` attributes from `MassfeatureproAdminBo`.

### 6.8. Extending

Because the module renders no storefront templates, themes have no storefront files to override. Back-office templates live in `views/templates/admin/` and are loaded by file path in `Massfeaturespro::renderTemplate()` with fallback to `module:massfeaturespro/...`.

## 7. Help

Product page: [https://mypresta.eu/services/administration-services/bulk-product-features-editor.html](https://mypresta.eu/services/administration-services/bulk-product-features-editor.html)

If you need technical assistance, sign in to your customer account on [mypresta.eu](https://mypresta.eu), go to the contact page and choose **Support for paid modules**. The form requires you to be logged in for paid modules, after which you can select this module directly from your purchase history.
