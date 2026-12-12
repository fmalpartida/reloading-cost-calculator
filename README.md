# Reloading Tracker 2.19.1: User Guide

Reloading Tracker is your complete bench-to-range companion. It starts as a production log: define your loads, record every pressing session with a unique lot number, and print a label for every box on your shelf.

It grows with you from there. Keep one inventory of your components. Work up new loads with a charge ladder and let the range results pick the best charge. Keep a list of your firearms so every range session is tied to the right gun. Log each range trip, star your best sessions, and see how many rounds are left in each lot. Upload target photos, mark the impacts, and get group statistics right away: extreme spread, mean radius, CEP50, and windage and elevation offset. Colour-coded groups let you compare several loads on the same target.

If you also care about costs, the app covers that too. Compare your reloads with factory ammunition, track how close you are to paying off your equipment, and see a side-by-side cost breakdown for any mix of loads. This part is optional; plenty of reloaders just want the log and the data.


> **DOWNLOAD:** A desktop version is available from the releases page: [**latest version**](https://github.com/fmalpartida/reloading-cost-calculator/releases/tag/v2.19.1). All previous versions are available [here](https://github.com/fmalpartida/reloading-cost-calculator/releases).


Want to try it out first?

> **ONLINE VERSION:** A working web version of the app is live at [**Try it out**](https://fmalpartida.github.io/reloading-cost-calculator). No install needed: open it in your browser and start logging.

> **YOUR DATA IS PORTABLE.** The web and desktop versions use the same export file, so you can move between them without losing your loads, journal, range log, firearms, or targets. See [Import & Export](#13-import--export). *The web version stores nothing online; your data stays in your browser.*

Enjoying Reloading Tracker? New features, bug fixes, and late-night coding sessions all run on coffee. If the app has saved you time at the bench, or saved you from a spreadsheet, consider buying me one!

[![Support via PayPal](https://img.shields.io/badge/Donate-PayPal-0070ba?logo=paypal&logoColor=white)](https://paypal.me/pacomalpartida)

## ⚠️ IMPORTANT SAFETY DISCLAIMER ⚠️

> **WARNING: DO NOT USE THE LOAD DATA IN THIS GUIDE.**
>
> Any load recipe shown in this guide (powder charges, bullet weights, COALs, or any other reloading data) is for **illustration purposes only**. These values are **not safe for use** in actual reloading.
>
> **Always build your loads from reliable, published reloading data** from reputable sources such as powder manufacturers, bullet manufacturers, or established reloading manuals. Never copy load data from screenshots, examples, or guides like this one.
>
> Improper reloading can result in serious injury, death, or property damage.

---

## Table of Contents

1. [Overview](#1-overview)
   - [Recommended Workflow](#recommended-workflow)
   - [Tabs at a Glance](#tabs-at-a-glance)
2. [My Ammo](#2-my-ammo)
   - [Adding a Reload Entry](#21-adding-a-reload-entry)
   - [Adding a Factory Ammo Entry](#22-adding-a-factory-ammo-entry)
   - [Managing Entries](#23-managing-entries)
   - [Load Status](#load-status)
   - [Default Taxes & Fees](#24-default-taxes--fees)
   - [Charge Workup (Load Development)](#25-charge-workup-load-development)
   - [Shotshells](#26-shotshells)
3. [My Components](#3-my-components)
   - [Adding a Component](#31-adding-a-component)
   - [Managing Components](#32-managing-components)
   - [Linking Inventory to Loads](#33-linking-inventory-to-loads)
4. [Firearms Registry](#4-firearms-registry)
   - [Adding a Firearm Profile](#41-adding-a-firearm-profile)
   - [Managing Firearm Profiles](#42-managing-firearm-profiles)
   - [Filtering and Searching](#43-filtering-and-searching)
   - [Card and Table Views](#44-card-and-table-views)
   - [Firearm Datasheet](#45-firearm-datasheet)
5. [Reloading Journal](#5-reloading-journal)
   - [Logging a Session](#51-logging-a-session)
   - [Managing Journal Entries](#52-managing-journal-entries)
   - [Printing a Lot Label](#53-printing-a-lot-label)
   - [Journal Statistics](#54-journal-statistics)
6. [Range Log](#6-range-log)
   - [Logging a Range Session](#61-logging-a-range-session)
   - [Managing Range Sessions](#62-managing-range-sessions)
   - [Starring Sessions](#63-starring-sessions)
   - [Range Log Statistics](#64-range-log-statistics)
7. [Targets](#7-targets)
   - [Target Analysis](#71-target-analysis-sub-tab)
     - [Creating a Target Record](#711-creating-a-target-record)
     - [Uploading and Calibrating the Image](#712-uploading-and-calibrating-the-image)
     - [Marking Impacts and Point of Aim](#713-marking-impacts-and-point-of-aim)
     - [Statistics Panel](#714-statistics-panel)
     - [Working with Groups](#715-working-with-groups)
     - [Aggregate View](#716-aggregate-view)
     - [Linking to a Range Session](#717-linking-to-a-range-session)
     - [Printing a Target](#718-printing-a-target)
     - [Aggregating Groups Across Targets](#719-aggregating-groups-across-targets)
   - [Target Generator](#72-target-generator-sub-tab)
     - [Creating a Target Sheet](#721-creating-a-target-sheet)
     - [Configuring Rings](#722-configuring-rings)
     - [Layout, Page Size, and Grid](#723-layout-page-size-and-grid)
     - [Annotations](#724-annotations)
     - [Managing Target Sheets](#725-managing-target-sheets)
     - [Printing a Target Sheet](#726-printing-a-target-sheet)
8. [Performance](#8-performance)
9. [Cost Analysis (Break-Even)](#9-cost-analysis-break-even)
   - [Load Selection](#91-load-selection)
   - [Equipment Costs](#92-equipment-costs)
   - [Reading the Chart & Stats](#93-reading-the-chart--stats)
10. [Cost Comparison](#10-cost-comparison)
11. [Guided Tour](#11-guided-tour)
12. [Settings & About](#12-settings--about)
13. [Import & Export](#13-import--export)
14. [Tips & Notes](#14-tips--notes)

---

## 1. Overview

### Recommended Workflow

The tabs follow the way reloading works, from the bench to the range. The steps without *(optional)* are the core. The others add detail when you want it.

![Reloading Tracker: main application and navigation tabs](./images/header-tabs.png)

**Step 1: Add your components**

Open **My Components** and add the powders, primers, bullets, and brass you use. Enter what you paid for each. Add how much you have on hand if you want to track stock. See [My Components](#3-my-components).

Your loads are built from these components. When a price changes, you update it here once, and every load that uses it follows.

> **For the cost features**, enter the price before tax and add the shipping you paid. Taxes are added in My Ammo (see [Default Taxes & Fees](#24-default-taxes--fees)), so including them here would count them twice. Update the price when you buy a new batch.

**Step 2 (optional): Add your firearms**

Open **Firearms** and add each gun with its caliber, barrel, and optic. See [Firearms Registry](#4-firearms-registry). You can skip this step: when you type a new firearm in the Range Log, it's added as a basic profile you can fill in later.

**Step 3: Define your loads**

In **My Ammo**, click **Add Ammo**. For a reload, pick each component from your list and enter the charge and COAL. For factory ammo, enter the box price and the rounds per box.

You can type a component by hand instead of picking it. Picking is better: prices, stock, and the **Missing** badge all depend on the link.

If you use Cost Analysis or Cost Comparison, add at least one factory ammo entry. It's the baseline your reloads are compared against.

**Step 4 (optional): Work up a new load**

To develop a new load, set its status to **In Development**. Then open the **Charge Workup** panel with the ladder icon on the load, and start a charge ladder. From there you plan the charges, log what you press, record results from the range, and promote the best charge to your load. Once the charge is settled, you can tune the seating depth with a COAL or CBTO ladder. See [Charge Workup](#25-charge-workup-load-development).

**Step 5: Log what you press in the Journal**

Each time you sit at the press, open the **Journal** and add an entry. Pick the load, then enter the date and the number of rounds. The app gives the lot its number.

Shortcut: in **My Ammo**, click **Log to Journal** (the journal icon) on a reload. The entry opens with that load already picked.

If the load's components are linked, click **Deduct from stock** on the entry. It takes what you used out of My Components.

Over time the Journal becomes your production history: what you made, when, and how much. It also feeds Cost Analysis.

**Step 6: Print lot labels**

Click **Print** on the journal entry. The label opens with the lot number and quantity filled in. Check it and print it. Stick it on the ammo box, so every box traces back to its lot.

**Step 7: Log your range session**

After a range trip, open the **Range Log** and add a session. Choose the firearm, the date, the distance, and the lots you shot. Each lot has its own round count, charge, COAL, and notes.

Shortcuts: in the **Journal**, click **Log to Range Log** on a lot to log it straight away. For factory ammo, click **Log to Range Log** (the target icon) on its card in **My Ammo**.

For velocity, paste the shot string from your chronograph, or import a Garmin Xero CSV. The app works out the average, ES, and SD.

Click a session to open its range report. Star the sessions with great results, so you can find them when you choose what to reload next.

> **The bench-to-range loop.** The Journal tells you what you made. The Range Log tells you how each lot shot. Together they show which loads are worth pressing again.

**Step 8 (optional): Analyse your targets**

Open **Targets**. In **Target Analysis**, add a photo of the target, set its scale, and mark each shot. The group statistics update as you go: extreme spread, mean radius, offset from your aim point, and more. Link the target to its range session to move between the two.

Before you go, you can design and print your own target sheets in **Target Generator**.

**Step 9 (optional): Find your best load**

Open **Performance**. It puts every load you've fired side by side, with bars for velocity, SD, group size, and mean radius. Filter by caliber, firearm, or type, or pick the loads to compare. See [Performance](#8-performance).

For one load, click its name in My Ammo. Its data sheet shows its results by charge.

**Step 10 (optional): Review your costs**

Once you have journal entries, open **Cost Analysis** and switch to **Rounds** mode. Your journal rounds are added for you. The chart shows how close you are to break-even and how much you've saved.

Use **Cost Comparison** to see which load is cheapest, or whether a factory box would have cost less.

---

Log consistently and, after a season, you'll have a full record of every lot you've pressed and how it shot.

---

### Tabs at a Glance

The app has eight main tabs in the bar at the top:

| Tab | Purpose |
|-----|---------|
| **My Ammo** | Library of all your ammo entries: reloads and factory |
| **My Components** | Global catalog of reloading components: powders, primers, bullets, and brass, plus hulls, wads, shot, and slugs for shotshells |
| **Firearms** | Registry of your firearm profiles: type, caliber, action, barrel, and twist data, plus a photo, serial number, price, and mounted optic details |
| **Journal** | Log pressing sessions with auto-incrementing lot numbers, dates, quantities, and notes |
| **Range Log** | Record range sessions: firearm, distance, lots fired, round counts, performance notes |
| **Targets** | Two sub-tabs. **Target Analysis**: upload target photos, mark impacts, and measure groups. **Target Generator**: design and print target sheets. |
| **Performance** | Every load you have fired side by side, with bars for velocity SD, group size and mean radius |
| **Cost Tools** | Two sub-tabs. **Cost Analysis**: when reloading pays off after your equipment costs. **Cost Comparison**: side-by-side costs for the loads you pick. |

An **Editor** tab appears automatically whenever you are adding or editing an ammo entry.

The top bar also has **Tour**, **About**, and **Settings**. Tour walks you through the app. About shows the version, author, and license. Settings covers display preferences such as theme, currency symbol, and cost precision.

**Customizing the tab bar**

A pencil-icon **Customize Tabs** button sits to the right of the tabs. Click it to open a dialog where you can:

- **Reorder tabs** by dragging them into any position using the grip handle, or with the up and down arrows on each row
- **Hide tabs** you do not use by unchecking them - at least one tab must always stay visible
- **Reset to Default** to restore the original order and visibility at any time

Your tab layout is saved automatically. A tab added in an update, such as **Performance**, appears next to where it sits by default, so your own order is kept.

![Reloading Tracker: main application and navigation tabs](./images/header-tabs.png)


![Reloading Tracker: Customizing tabs](./images/custom-tabs.png)

---

## 2. My Ammo

The **My Ammo** tab is your ammunition library. Reloads come first, then factory ammo, each sorted by name, A to Z. Each group's header has a **+** button to add an entry of that type. Inside each group, entries are split into **Handgun**, **Rifle**, and **Shotgun**, with anything else under **Uncategorized**.

![Screenshot: My Ammo tab showing reload and factory cards](./images/my-ammo.png)

### 2.1 Adding a Reload Entry

Click **Add Ammo** in the top-right corner, or the **+** button in the **Reloads** section header. The Editor opens with **Reload** already selected. Fill in these sections:

**Ammo Information**
- **Name**: identifies the cartridge. Required.
- **Load Type**: Reload or Factory.
- **Ammo Class**: Metallic Cartridge or Shotshell. Picking Shotshell switches the form to shotshell components, see [Shotshells](#26-shotshells).
- **Category**: groups the entry in My Ammo and narrows the caliber list to that category. Cartridges are **Handgun** or **Rifle**, and the category fills in from the caliber until you pick one yourself. Shotshells are always **Shotgun**.
- **Status**: the development state of the load. See [Load Status](#load-status) below.
- **Caliber**: the cartridge designation (e.g. *9mm Luger*, *.308 Win*). This is added when defining the bullet.
- **COAL**: cartridge overall length for this load. Printed on the lot label.
- **Notes**: optional free-text field for dates or any other reference.
- **Photo**: optional. Upload a photo of your rounds. iPhone HEIC photos are converted automatically. It shows as a thumbnail on the card and in table view (see [2.3](#23-managing-ammo-entries)). Click **Remove** to clear it.

**Powder**
- Powder name, measurement system (Imperial grains or Metric grams), price per lb/kg, and charge weight per round.

**Primers**
- Primer name, price, and the quantity that price covers (default 100).

**Bullets / Projectiles**
- Bullet description, weight, diameter, caliber, price, and quantity (default 100).

**Brass / Cases**
- Brass description, price, quantity, and how many times each case will be reloaded before replacement. The cost per round is divided by this reuse count.

**Stock**
- Rounds in hand come from the Journal. Each lot you press for this load adds rounds, and rounds you log against those lots in the Range Log are taken off. Archived lots don't count. The only field here is **Alert Below (rounds)**: when rounds in hand fall to or below this number, the stock pill turns orange.

**Sales Tax**
- The sales tax percentage applied to your total component cost.

A **Live Preview** panel on the right updates as you type. It shows the cost per round and totals for 50, 100, and 1000 rounds.

![Screenshot: Load editor: Reload Data form with live preview](./images/load-editor.png)

Click **Save Load** or **Update Load** when done. The entry shows up in My Ammo right away and is available in Cost Comparison and Cost Analysis.

### 2.2 Adding a Factory Ammo Entry

Click **Add Ammo** or the **+** button in the **Factory** section header. The Editor opens with **Factory Ammo** pre-selected. **Ammo Information** is the same as for reloads, including **Photo** (see [2.1](#21-adding-a-reload-entry)). The form then shows:

**Stock** *(optional)*
- Tracks how many rounds of this ammo you have left. Enter the boxes you bought in **Add Boxes** and click **Add**, or just save. Boxes add up in the **Lifetime total** below the field. To fix a mistake, enter a negative number and click **Add**. The total never goes below zero.
- **Alert Below**: optional. Pick **Boxes** or **Rounds** with the switch next to the label. When what's left reaches this number, the stock pill turns orange.
- Tracking starts the day you first add boxes. Rounds left = *Lifetime total × Rounds per Box*, minus the rounds of this ammo you log in the Range Log from that day on. Earlier sessions don't count, so start with the boxes on your shelf today. A session dated that same day does count.
- Ammo that tracked stock before 2.17.1 still counts every session, so its numbers stay the same.
- While stock is tracked, the **Live Preview** shows the boxes and rounds in hand, with a **Low** badge when you're below your alert. It updates as you type, before you save.
- To skip stock tracking for this ammo, leave **Add Boxes** empty. Stock stays hidden until you add at least one box.

**Base Factory Price**
- Price per box and rounds per box.
- Rounds per box starts at the usual box size: 50 for handgun, 20 for rifle, and 25 for shotshells. It follows the category you pick until you type your own number.

**Factory Taxes**
- Sales tax (%), State excise tax (%).

**Additional Fixed Cost**
- A flat fee spread over a number of rounds, useful for background check fees (e.g. $25 over 500 rounds = $0.05/rd extra) if applicable in your State.

![Screenshot: Load editor: Factory Ammo Data form](images/factory-ammo.png)

### 2.3 Managing Ammo Entries

Each card leads with what sets the load apart. The header shows the name and caliber. Below it, the top row shows the **Bullet** and its weight, the **Powder** and its charge, and the **COAL** or **CBTO**. Amounts are in bold. A smaller grey line under it lists the primer and brass, which are often the same across loads. Shotshells show the shot or slug instead of the bullet, and the wad on the grey line. Factory ammo shows the bullet and its shell specs.

A card without a photo shows a colored **caliber tag** in its place, for example *9mm* or *45 ACP*. Each caliber gets its own color, in the order your calibers first appear. Up to eight calibers never share a color. Every card also has a thin left edge in its caliber color, photo or not. To turn the edge off, use **Caliber Color Edge** in Settings.

The line at the bottom shows the stock pill, when you last used the load, and the cost per round. Last used reads like *Shot 12 days ago* or *Pressed Mar 3*. It comes from your Journal and Range Log. A note shows as a short preview; hover over it to read it all.

On a card, the **⋯** button is always there. The other action buttons appear when you hover over the card. In table view they're all in the row. These are the actions:

| Button | Action |
|--------|--------|
| 📓 Log to Journal | Reloads only. Opens a short dialog to log a pressing session. See below. |
| 🎯 Log to Range Log | Factory ammo only. Opens a short dialog to log rounds fired. See below. |
| ✏️ Edit | Opens the entry in the Editor tab |
| 🖨 Print | For reloads, lets you print a label or the data sheet. Factory ammo opens its data sheet straight away. |
| ⋯ More | **Performance**, **Pin to top** (or **Unpin**), **Duplicate** (useful for variants of the same load), **Set to** another status, and **Delete**. |

**Logging from My Ammo**

Click 📓 **Log to Journal** on a reload to record a pressing session without leaving My Ammo. Enter the **Rounds pressed** and pick the **Brass** (or **Hull** for shotshells). The dialog shows the lot number it will use. The lot is dated today and appears in the Journal like any other.

Click 🎯 **Log to Range Log** on factory ammo to record rounds fired today. Enter the **Rounds fired**, then check the **Firearm** and **Distance**. Both start from the last session that used this ammo. The firearm list shows only firearms of the same caliber. If you track stock for it, the dialog shows how many rounds are left and won't log more.

The buttons don't appear on retired or draft ammo.

Delete asks you to confirm and names the load. If the load has Journal history, the dialog also offers **Retire instead**, which hides it and keeps that history.

Click the **⌄** chevron at the right of the stock line to expand a card and see the full component cost breakdown and volume costs. Click the small arrow at the left of the **Reloads** or **Factory** header to collapse that whole section; the app remembers it.

**Finding ammo**

Use the **Search** box to filter by name, caliber, type, or component name. The words you typed are highlighted on the cards and in the table.

The row under the page title holds the count and the **filter chips**. Click a chip to turn it on; click it again to turn it off. Each chip shows how many loads it matches.

| Chip | Shows |
|------|-------|
| **Low stock** | Ammo at or below its alert, or out of stock. Appears only when something needs pressing or buying. |
| **In stock** | Only ammo with rounds in hand. It hides used-up ammo, reloads with no Journal lots, and factory ammo with no boxes added. The app remembers it. |
| **Active**, **In Dev**, **Draft** | Ammo with that status. Turn on several to see any of them. A chip appears only when some ammo has that status. |
| **Has workup** | Ammo with a charge or seating workup, or in development. |

When the **Reloads** or **Factory** section holds more than one caliber, **caliber chips** appear in its header bar, each with a count. Click a caliber to show only that caliber; click it again, or **All**, to go back. Each section filters on its own: you can show only your 6.5 Creedmoor reloads and still see all factory ammo. All chips work together with search. If nothing is left to show, click **Clear Filters** to reset the search and all the chips.

**Pinned ammo**

Pick **Pin to top** in a load's **⋯** menu to keep it at the top of its section. A small pin shows before its name. Pinned ammo stays on top whatever the sort, in cards and in the table. Pick **Unpin** to put it back in order.

**Cards and table**

Switch between **Cards** and **Table** with the buttons next to the search box. Table view is denser and easier to scan when you have many entries. Long bullet, powder and primer names end in **…**; hover to see the full name. The action buttons stay at the right edge while the table scrolls sideways. In the table, rows without a photo show the caliber tag in the Photo column.

Both views start sorted by name, A to Z. In card view, the sort menu picks both the field and the direction, for example **Price: low to high**. **Recently used** puts the ammo you pressed or shot most recently first; ammo you never used goes last. In table view, click a column header to sort. Switching views goes back to A to Z.

**Stock display**

Ammo that tracks stock shows a **stock pill** on the card and a **Stock** column in table view. Factory ammo shows rounds and boxes left, e.g. *250 rds · 5 boxes* on the card and *250 rds (5 boxes)* in the table (see [2.2](#22-adding-a-factory-ammo-entry)). Reloads show the rounds left in their active Journal lots, e.g. *240 rds*, which matches the Journal's **Remaining** column (see [2.1](#21-adding-a-reload-entry)). Ammo with no stock tracked shows a grey **Not tracked** pill. Hover over it to see how to start tracking.

On the card, the pill sits on the line under the recipe. Its color shows where you stand: **green** while you have stock, **orange** at or below your **Alert Below** threshold, and **red** at zero. Draft and retired ammo shows zero in grey, since you don't expect stock there. The table view shows the same pill. Hover over the pill to see how the number is worked out.

![Screenshot: Expanded ammo card showing component breakdown](images/ammo-viewer.png)

**Missing components**

A reload shows an orange **⚠ Missing** badge next to the stock pill when a linked component can't cover even one round. For example, you're out of primers, or you have less powder than one charge. It also shows when a linked component was deleted from My Components; the tooltip marks it *(deleted)*. Hover over the badge to see which components. In table view, a small **⚠** sits next to the name instead.

Only components linked from My Components (see [3.3](#33-linking-inventory-to-loads)) are checked. Stock is checked only when **Stock on hand** is set. To clear a *(deleted)* warning, link the load to another component in the Editor.

![Screenshot: Component missing to build load badge.](./images/load-component-missing.png)

**Value on hand**

Each section header (**Reloads**, **Factory**) shows what your ammo on hand is worth: rounds left × cost per round. The **Total** at the right end of the filter row adds both sections. Retired loads never count. Search and the **Low stock** tag don't change the totals; a section's caliber filter does.

**Photo thumbnails**

Ammo with a photo (see [2.1](#21-adding-a-reload-entry)) shows it as a thumbnail on the card and in the table's Photo column. Hover over the thumbnail to see the ammo's name, caliber, weight, and cost per round, plus the price per box for factory ammo or the powder, charge and primer for a reload, just like firearm thumbnails (see [4.4](#44-card-and-table-views) and [4.5](#45-firearm-datasheet)).

![Screenshot: My Ammo card and table showing a factory ammo photo thumbnail](./images/ammo-photo-thumbnail.png)

![Screenshot: Ammo photo hover popup showing name, caliber, weight, price, and cost per round](./images/ammo-datasheet-popup.png)

**The printed Data Sheet**

Click the ammo's name on its card or table row to open its **Data Sheet**. You can also click the print button and choose **Data Sheet**. It sums up one load on a single page, in the same style as the range report (see [6.2](#62-managing-range-sessions)). The dialog shows it exactly as it prints.

- At the top: the ammo's photo on the left of its name, with the caliber, type and status below. The cost per round sits on the right.
- When you've shot it, a strip with rounds fired, average velocity with SD, and the best group.
- **Recipe** (or **Ammo** for factory) next to **Cost per round**: the parts of the cost and the price for 50, 100 and 1,000 rounds. A reload shows photos of its linked powder, primer, bullet and brass when they have one (see [3.3](#33-linking-inventory-to-loads)).
- **Performance**, once you've shot it. Factory ammo gets one row covering every session; a reload gets one row per charge, with average velocity, SD, ES, group, mean radius and 2σ radius, each with a bar like the Performance tab (see [8](#8-performance)). When a charge has several lots or groups, the row shows their average, with the min–max under each bar. Groups average in the highlighted unit. The current charge is in bold and highlighted. The best group and lowest SD are in blue.
- **Charge workup**, a chart of the ladder, when there's development data (see below).
- **Performance by COAL** (or **CBTO**) and a **Seating workup** chart, when the load has a seating ladder (see below).
- **Velocity & group by charge**, for a reload without a workup that you've fired at two or more charges: the same chart as the Charge Workup panel, from your Range Log lots.
- **Range sessions** with a by-lot table, and **Journal lots**, when printed from the Range Log statistics. With these, the sheet is titled **Ammo Range Report**; opened elsewhere it's the **Ammo Datasheet**.

The switches at the top: **Units** (Imperial or Metric, for velocity, groups and distances), **Highlight** (inches or MOA first, mm/cm or MIL in metric, shown when there's a group), **Include Journal lots** and **Include photos**. **Units** starts at your Settings choice. Once you change it here, the data sheet remembers your choice. The app also remembers **Highlight**. A long sheet shrinks to fit one page when printed.

![Screenshot: Printed load data sheet showing the reload component photo strip in the Components section](./images/datasheet-component-photos.png)

### Load Status

Every ammo entry has a **status** that shows where it is in your development cycle. Draft, In Development and Retired cards show it as a tag on the top edge. The table shows it as a softly colored pill in the Status column. In Development rows are also tinted blue, and retired rows are dimmed.

| Status | Meaning |
|--------|---------|
| **Draft** | Entered for cost estimation only; not yet range-verified. Cards show a dashed border as a visual reminder. |
| **In Development** | Actively being worked up at the bench or range. Eligible for Journal logging. Unlocks the **Charge Ladder Setup** section in the Editor and the **Charge Workup** panel on the load card. |
| **Active** | Proven load, ready to press. Eligible for Journal logging. |
| **Retired** | Recipe superseded or no longer in use. Hidden from default views but preserved in all history and journal entries. |

**Changing the status**
- In card or table view: open the **⋯** menu and pick **Set to** a status.
- In the Editor: the Status field appears in the Ammo Information section next to the load type.

![Screenshot: Load Editor showing expanded load status](images/load-editor-status.png) 

**Retired loads**
Retired entries are hidden by default. When a section has retired entries, a **"N retired"** link appears in its header bar. Click it to show them; click **"hide retired"** to hide them again. If every load is retired, the page says so and offers a button to show them.

![Screenshot: Ammo card showing expanded load status](images/load-card-status.png)

> **Status changes never affect the Journal or Range Log.** A retired load keeps its full history; it's only hidden from the library.

### 2.5 Charge Workup (Load Development)

The **Charge Workup** panel is the built-in load development workflow. Plan a charge ladder, log pressing sessions from the panel, record velocity and group size for each step, and promote the winning charge to your load. Then tune the seating depth the same way.

#### Setting up a charge ladder

A reload that is **In Development** shows a **ladder icon (⟑)** on its card and in the table's action column. You can start the ladder from the panel or from the Editor.

**From the panel**

1. Click the ladder icon. With no ladder yet, the panel offers **Start charge ladder** and **Start seating ladder**.
2. Click **Start charge ladder**. Fill in **Lowest**, **Highest**, **Step** and **Rds/step**. They start two steps either side of the current charge.
3. Click **Start ladder**.

**From the Editor**

1. Create or edit a reload entry and set **Status** to **In Development**.
2. A **Charge Ladder Setup** section appears at the bottom of the Editor form. Fill in:

| Field | Description |
|-------|-------------|
| **Min charge** | Starting charge in your ladder (e.g. 38.0 gr) |
| **Max charge** | Upper bound of the ladder (e.g. 42.0 gr) |
| **Step size** | Increment between each step (e.g. 0.5 gr) |
| **Rounds per step** | How many rounds to press at each charge weight (e.g. 20) |

3. Save the load.

![Screenshot: load card showing the ladder workup icon in the action buttons](./images/workup-ladder-icon.png)

A dot on the ladder icon shows the seating workup: **orange** while it or a charge retune is open, **green** once it's done.

#### The Charge Workup panel

Click the ladder icon to open the **Charge Workup** panel. It contains three main areas:

**Load info bar**

Shows the load name, caliber, and ladder range (e.g. *38.0–42.0 gr · step 0.5 gr · 20 rds/step*). While the load is In Development, a pencil button lets you edit the min, max, step, and rounds right in the bar. A promoted charge shows a green *Promoted: X gr* badge.

**Charge ladder table**

Each ladder step is a row, whether it's still planned or already fired.

| Column | Description |
|--------|-------------|
| ☐ | Checkbox to include this charge in the next batch log |
| **Charge** | The charge weight; a ✓ badge marks the promoted charge |
| **Lot(s)** | Lot number chips for each journal entry at this charge |
| **Qty** | Total rounds pressed at this charge |
| **Sessions** | Number of range sessions that include these lots |
| **Avg fps** | Average muzzle velocity across all sessions for this charge |
| **Avg SD** | Average standard deviation |
| **Best Group** | Best (smallest) group size recorded at this charge |
| **Promote** | Promotes this charge as the final load. Shown when the charge has data and the load is In Development. |

Rows with data are lightly tinted. The promoted row is green.

To drop a charge you haven't loaded yet, click its 🗑 **Remove charge** button. The button only shows on charges with no lots, while the load is In Development. Charges you've already loaded stay, because their lots live in the Journal.

![Screenshot: Charge Workup panel, charge ladder table with planned and fired rows, promoted row highlighted](./images/workup-panel-table.png)

**Logging entries from the workup panel**

Charges you haven't loaded yet are checked. Charges that already have a lot start unchecked; check one to press another lot. Uncheck any you won't press this time, then click **Log N Entries**. The app creates one Journal entry per checked charge, dated today, using the rounds per step and the current lot numbers of the load's linked components.

> You can also add a **one-off charge** outside the ladder: type it in the *Add charge* field below the table and click **Add**. The new row is checked for the next batch log; no journal entry is written yet.

**Performance chart**

Once at least two steps have results in the Range Log, a chart appears below the table:

- **Avg fps** (grey line, left axis): average velocity per charge. The axis fits the readings.
- **Lot fps** (pale grey dots): the velocity of each lot.
- **Best group** (blue line, right axis): the best group at each charge. Lower is tighter.
- **Lot group** (pale blue dots): each lot's group size.
- A dashed line marks the load's **current** charge.

On the printed data sheet, dashed lines show the slowest and fastest shot at each charge, with the band between them shaded. A charge on its own shows them as a small range bar. They need a shot string. Charges sit on a true scale, so uneven gaps show. A charge needs a velocity in the Range Log to show on the speed line; with no velocities at all, only the group line is drawn. Hover over a point to see its value, or over a dot to see which lot it belongs to. The printed data sheet uses the same chart.

![Screenshot: Charge Workup panel, performance chart showing velocity and group curves with individual lot markers](./images/workup-panel-chart.png)

#### Promoting a charge

When the data shows a clear node (a charge with low velocity SD and small groups), click **Promote** on that row and confirm.

Promoting a charge:
- Sets the load's **powder charge** to the promoted value.
- Changes the load's status to **Active**.
- **Stars** all Journal entries for the promoted charge so they are easy to find in the Journal and Range Log.
- **Unstars** any entries that belonged to a previously promoted charge (on re-promotion).

The load is now an active recipe, and the panel switches to a history view of the full development record.

#### Starting a new development cycle

To refine the load further, open the workup panel and use the **In Dev / Active** toggle in the footer. The load goes back to In Development and keeps all its data. You can then change the ladder, add steps, or press more lots.

![Screenshot: Charge Workup panel footer, status toggle and Log Entries button](./images/workup-panel-footer.png)

#### Seating depth workup (COAL or CBTO)

Once the charge is settled, tune the seating depth with a seating ladder. It follows the load: it uses **CBTO** when the load has one, and **COAL** otherwise.

The charge must be settled first. If the load has a charge ladder, promote a charge before you start. Without a charge ladder, the load's charge is used.

1. Open the workup panel and click **Start seating ladder**.
2. Fill in **Longest**, **Shortest**, **Step**, **Unit** (mm or in) and **Rds/step**. Longest starts at the load's current length.
3. Click **Start ladder**.

> **Shorter seating raises pressure.** Start long, work down, and stay within your load data.

Every lot from the seating ladder is pressed at the settled charge. The charge stays the same even if you change the recipe later.

The seating ladder works like the charge ladder. Log lots, add or remove values, record range results and read the chart. Click **Promote** on the best length. It becomes the load's COAL or CBTO, the load is set to **Active**, and its lots are starred.

When a load has both ladders, use the **Charge** and **Seating** switch at the top of the panel to move between them.

#### Retuning the charge after seating

A new seating depth can change the velocity. After you promote a seating value, the panel shows **Retune charge**.

1. Click **Retune charge**.
2. Fill in the ladder. It starts two steps either side of the current charge.
3. Click **Start ladder**.

The retune ladder runs at the promoted seating depth. It shows *at COAL 29.4mm* (or CBTO) in its range. Only lots pressed at that length count in the table and chart. Lots from earlier depths stay in the Journal and the Range Log.

The retune replaces the earlier charge ladder in the panel. The load goes back to **In Development** until you promote a charge.

![Screenshot: Charge Workup panel in Seating mode, COAL ladder table with the Charge and Seating switch and the Retune charge strip](./images/workup-seating-panel.png)

#### Workup data in the printed data sheet

When you print a load's **Data Sheet** from My Ammo, it includes the Charge Workup card if there's development data: the ladder summary and the chart. The figures for each charge are in the **Performance** card above it.

Until you promote a charge, the recipe's Powder line shows the current charge and the workup range, for example *Win. 231 · 4.3 gr · workup 4–4.4 gr*.

With a seating ladder, the sheet adds a **Performance by COAL** (or **CBTO**) card and a **Seating workup** chart. Until you promote a length, the COAL or CBTO line shows the seating range, for example *29.6mm · workup 29.2–29.6 mm*.

![Screenshot: Printed load data sheet, Charge Workup section with charge table and performance chart](./images/workup-datasheet-print.png)

---

### 2.4 Default Taxes & Fees

The default taxes are the tax values filled in on every new entry. The **Taxes** button in the filter row of My Ammo shows the reload (**R**) and factory (**F**) rates. Hover over it to see them all. Click it to open the editor below it. Click **Done**, press Escape, or click anywhere else to close it.

- **Reload**: sales tax percentage applied to reload component costs.
- **Factory**: sales tax %, excise tax %, fixed fee amount, and the number of rounds that fee covers.

Click **Apply to All** to apply the current defaults to every existing entry. You'll be asked to confirm, with the number of loads it will change.

![Screenshot: Default Taxes panel](images/default-taxes.png)

To reset a single entry, use the **Reset to defaults** link in the Editor.

### 2.6 Shotshells

Set **Ammo Class** to **Shotshell** in the Editor for shotgun reloads or factory shells. The **Caliber** field becomes **Gauge** (*12 ga*, *20 ga*, *.410 bore*, and so on). Two fields are added: **Shell Length** (e.g. *2-3/4"* or *70 mm*) and **Projectile** (**Shot**, **Buckshot**, or **Slug**).

**Reloaded shotshells**

The reload form swaps the cartridge sections for shotshell ones:

- **Powder** and **Primers** work exactly as for metallic loads.
- **Shot / Buckshot**: description, material (lead, plated lead, steel, bismuth, tungsten), shot size, pellet count for buckshot, price per lb or kg, and the **Payload** per shell. Payload is in ounces (Imperial) or grams (Metric), matching US and European manuals.
- **Slug**: description, weight in grains, price, and the quantity that price covers.
- **Wads**: description, type (plastic, fiber, custom), price, and the quantity that price covers.
- **Hulls**: replaces Brass / Cases, with the same price, quantity, and times-reloaded fields.
- **Crimp** and **Published Velocity** are optional recipe notes. COAL, CBTO, and the Charge Ladder don't apply to shotshells and are hidden.

Hulls, wads, shot, and slugs can be picked from My Components like any other component (see [3.3](#33-linking-inventory-to-loads)). Hulls, wads, and slugs saved with a gauge only appear for loads of that gauge. The cost breakdown lists the shot, wad, and hull cost per shell.


**Factory shotshells**

Factory entries take the same gauge, shell length, and projectile, plus optional payload, shot material and size, pellet count, slug weight, **Dram Equivalent**, and **Velocity**. Pricing, taxes, and stock work as for any factory ammo (see [2.2](#22-adding-a-factory-ammo-entry)).


> Shotshell recipes are tested as an exact combination of hull, primer, powder, wad, and payload. Don't swap any one of them without published data for the new combination.

---

## 3. My Components

**My Components** is your catalog of reloading components. Define each component once, then pick it from a list when you edit a reload, instead of retyping names and prices. When a price changes, update it here and every linked load updates.

![Screenshot: My Components tab showing grouped components with filter tags](./images/my-inventory.png)

There are eight component types: **Powder**, **Primer**, **Bullet**, and **Brass** for cartridges, plus **Hull**, **Wad**, **Shot**, and **Slug** for shotshells. Each type has its own section, with a colored edge that matches its icon.

The row under the page title shows the count, the **filter tags** and the grand total. Filter tags narrow the list to one type. Click a tag to filter; click it again to clear. When anything is at or below its alert, or out of stock, a **Low stock** tag appears too. Click it to see only what you need to buy.

![Screenshot: My Components: filter tags and grouped sections](./images/inventory-filter-tags.png)

Use the **Search** box to find components by name or notes. The words you typed are highlighted on the cards and in the table.

The **Bullets**, **Brass**, and **Hulls** sections get **caliber chips** in their header bar (gauges for hulls) once they hold more than one caliber. Each chip shows a count. Click a caliber to show only that caliber; click it again, or **All**, to go back. Each section filters on its own, and its cash total follows the selected caliber.

Bullets, brass and hulls without a photo show a colored **caliber tag** in place of the type icon, in the same color as your ammo of that caliber. Their cards also get a thin left edge in that color. To turn the edge off, use **Caliber Color Edge** in Settings.

Like My Ammo, My Components has **Cards** and **Table** views. Click the small arrow at the left of a section header to collapse it; the app remembers it.

### 3.1 Adding a Component

Click **Add Component** in the top-right corner, or the small **+** in a section header to start with that type selected.

The form has labeled sections: **Specs** for bullets, wads, shot and slugs, **Basics** for brass and hulls, and **Consistency & Fit** and **Annealing** for brass. Every type ends with **Pricing**, **Stock** and **Notes**, in that order, so the price always sits just above the stock.

**Component Type**  
Pick one of the eight types at the top of the form. The type can't be changed after saving; to use a different type, create a new component and delete the old one.

**Name / Description** *(required)*  
A descriptive label, e.g. *Titegroup*, *CCI 500 Small Pistol*, *124gr FMJ RN*, *Mixed once-fired 9mm*.

**Photo** *(optional)*  
Upload a photo of the component. iPhone HEIC photos are converted automatically. The photo is resized for storage and shown as a thumbnail on the card or in the table's Photo column (see [3.2](#32-managing-components)). Click **Remove** to clear it.

**Price** *(required)*  
What you paid, before tax and with shipping added. Taxes are applied in My Ammo, so don't include them here. For powder and shot, this is the price per pound (Imperial) or per kilogram (Metric). For everything else, it's the total price for the quantity below.

**Quantity / Weight** *(required)*  
- *Powder, Shot*: the weight the price covers (lb or kg). A 1 lb jug at $28.99 and a 4 lb jug at $89.99 both work out to the right price per pound in a load.
- *Primer, Bullet, Brass, Hull, Wad, Slug*: the number of units the price covers (e.g. 100 primers for $15.99).

**Measurement System** *(powder and shot)*  
Select **Imperial (lb)** or **Metric (kg)**. Loads linked to this component use the same system.

**Shotshell specs** *(optional)*  
- *Hull*: **Gauge**, **Shell Length**, and **Times Reloaded** (required, same as brass).
- *Wad*: **Gauge** and **Wad Type**.
- *Shot*: **Material** and **Shot Size**.
- *Slug*: **Gauge** and **Weight (grains)**.

A hull, wad, or slug with a gauge set only appears in the Editor for loads of that gauge.

**OAL (Overall Length)** *(bullet only, optional)*  
The bullet's overall length, with an **in** / **mm** unit next to it. The unit starts at your Imperial/Metric setting. Switching it converts the number, e.g. *1.169 in* becomes *29.6926 mm*.

**OAL and Case Capacity** *(brass only, optional)*  
- **OAL (Overall Length)**: the case length, with an **in** / **mm** unit. Switching the unit converts the number, as for bullets.
- **Case Capacity (water)**: how much water the case holds, in **gr** or **g**. Switching the unit converts the number, e.g. *56.2 gr* becomes *3.642 g*.

**Times Reloaded** *(brass only)*  
How many times each case can be reloaded before you replace it. The brass cost is spread across that many rounds.

**Consistency & Fit** *(brass only, optional)*  
Fields for precision reloading, where case-to-case consistency matters:
- **Case Weight (gr)**: average case weight, useful for checking a lot's consistency or comparing a new batch.
- **Weighed Cases (gr)**: type or paste the weight of each case you weighed, separated by spaces or commas. The form shows the count, average, lightest to heaviest, spread and SD as you type, and the average fills **Case Weight**.
- **Dedicated Firearm**: pick one of your firearms. Use it when brass is fire-formed to one chamber (common with tight-neck or custom chambers) and shouldn't be mixed with brass for another rifle in the same caliber.
- **Shoulder Bump**: the shoulder bump you aim for when full-length sizing this brass, e.g. *0.002*. It has the same **in** / **mm** unit as OAL, and switching converts the number.

**Annealing** *(brass only, optional)*  
- **Annealer**: the machine or method used, e.g. *AMP Press*, *torch*.
- **Annealer Settings**: free text for your process, e.g. *PID 4, 5.5s dwell*.

**Stock on hand** *(optional)*  
How much you have now. The unit depends on the type:
- *Powder, Shot*: weight in lb or kg (matching the measurement system you selected)
- *Primer, Bullet, Brass, Hull, Wad, Slug*: individual count

Leave it blank to skip stock tracking. The card and table then show a grey **Not tracked** pill. Only components with stock set can be deducted from the Journal.

**Alert below** *(optional)*  
A low-stock threshold, in the same unit as **Stock on hand**. At or below it, the stock pill turns orange. It's only a reminder; nothing is blocked.

**Lot #** *(optional)*  
The manufacturer's lot code for the batch you have on hand, e.g. *VG-2291*. New Journal entries record it automatically (see [5.1](#51-logging-a-session)), so update it when you open a new jug of powder or box of primers.

**Notes**  
Optional free-text field for suppliers or any other reference.

Click **Save**. The card appears in its section right away.

![Screenshot: Add/Edit component form panel](./images/inventory-add-form.png)

Each component card shows:
- The photo (or type icon) and name, with a one-line spec summary under the name, e.g. *124 gr · .355 · 9mm Luger · OAL 1.169 in* for a bullet, or *9mm Luger · 5× reloads* for brass
- **Stock**: a pill, if you track stock. It's **green** while you have stock, **orange** at or below your alert, and **red** at zero, the same as My Ammo. Powder and shot show two decimals; hover over the pill for the exact amount and your alert level.
- **Value on hand**: what that stock is worth, next to the pill
- **Stock bar**: shown when you set an alert. The bar is your stock and the tick is your alert, on the same scale. With plenty in stock, the bar is full and the tick sits near the start. When stock drops below four times your alert, the tick stays a quarter of the way along and the bar shrinks toward it.
- **Price**: the cost per unit (e.g. *$22.50/lb*, or *$0.16 ea* for a primer). Prices per pound or kilo always show two decimals. The form keeps the price and quantity you entered; the card and table show only the per-unit cost.
- **Lot**: the lot number on hand, shown only when one has been entered.
- **Journalled** and **Deducted**: how much the Journal has used. See below.
- Notes (if any), as a short preview at the bottom

Brass with **Consistency & Fit** or **Annealing** data shows a **Details** entry with an icon for each: a ruler for Consistency & Fit, a flame for Annealing. Hover over an icon to see the details.

![Screenshot: Inventory card showing price and per-unit fields](./images/inventory-card.png)

### 3.2 Managing Components

Click a card to edit it. On a card, the **⋯** button is always there. The other action buttons appear when you hover over the card. In table view they're all in the row. These are the actions:

| Button | Action |
|--------|--------|
| ✏️ Edit | Opens the component for editing. The type can't be changed. |
| 📦 Archive | Retires the component without deleting it. Becomes **Restore** on an archived component. See below. |
| ⋯ More | **Duplicate** makes a copy with *(copy)* added to the name, handy when a component comes in several package sizes. **Delete** removes it for good; linked loads keep their last values but are no longer linked. |

![Screenshot: Inventory card action buttons](./images/inventory-card-actions.png)

**Archiving components**

When you stop using a component, such as a powder you won't buy again, archive it instead of deleting it. You'll be asked to confirm. Archived components are hidden from the list, left out of the cash totals, and no longer offered in the Editor's inventory lists or the Journal's brass and hull lists. Loads already linked to one stay linked.

When anything is archived, the count at the start of the filter row ends with an **"N archived hidden"** link, and each section header shows **"N archived"**. Click either to show archived components, and click **hide archived** to hide them again. Archived cards are dimmed and tagged **ARCHIVED**; table rows get a red edge and an **Archived** tag. Click **Restore** to make one active again.

![Screenshot: Archived components, showing archived component tag and link to hide them at the top.](./images/archived-components.png)

In **Table view**, the **Stock** column shows the same colored pill, with its unit (*primers*, *rounds*, *cases*, *hulls*, *wads*, *slugs*, *lb*, or *kg*), or **Not tracked** if not set. The **Level** column shows the same stock bar as the card, for components with an alert set. Hover over it for the amount and your alert. The **Used** column shows the Journal usage: the journalled amount on top, the deducted part under it.

**Journal usage**

Each component shows how much of it your Journal lots have used:
- **Journalled**: everything pressed with it, across all Journal lots.
- **Deducted**: the part of that you took out of stock with the Journal's stock button (see [5.2](#52-managing-journal-entries)).

Amounts use the component's stock unit: primers, rounds, cases, lb or kg. Hover over the Journalled figure to see how many lots it covers. A lot counts toward the components its load links to, and an overridden brass counts toward that brass. Archived components keep their figures, so you can see how much of an old lot you used. Components no lot has used show nothing. The **Lot #** column shows the lot number, or a dash.

For brass, an **Info** column holds the same Consistency & Fit and Annealing icons as the cards.

**Sorting**

In **Card view**, the sort menu orders components by name, price, or stock, in either direction (for example **Stock: low to high**), or **None** (the order you added them). It starts on **Name: A–Z**.

In **Table view**, click the **Name**, **Price**, or **Stock** column header instead. The table starts sorted by name, A to Z. Each click cycles through ascending, descending, and no sort. Switching views goes back to A to Z.

**Photo thumbnails**

Components with a photo (see [3.1](#31-adding-a-component)) show it as a thumbnail in place of the type icon on the card, or in the table's Photo column. Components without a photo show their type icon there instead, or the caliber tag for bullets, brass and hulls. Hover over the thumbnail or icon, or tab to it and press Enter, to see the name, type, price, stock, lot number, and key specs.

For brass, the popup also shows the OAL, case capacity, annealer and its settings. With two or more weighed cases, it shows the weight range, spread and SD.

![Screenshot: My Components card and table showing a photo thumbnail and hover popup](./images/inventory-photo-popup.png)

**Cash-in-hand totals**

Each section header shows the total value of that section's stock (quantity × price). A grand total sits at the top of the page. Archived components never count. Search and filter tags don't change the totals, but a section's caliber filter does: pick .308 Win in Bullets and you see only the value of your .308 Win bullets, and the grand total follows.

### 3.3 Linking Inventory to Loads

When you create or edit a reload in the **Editor**, each component section (Powder, Primers, Bullets, Brass, and for shotshells Shot, Slug, Wads, Hulls) has a **Select from inventory** dropdown. Pick an item and its fields fill in, and a **linked badge** appears. Bullets and brass show their caliber and hulls their gauge, so similar names are easy to tell apart.

![Screenshot: Load editor with inventory dropdown and linked badge](./images/inventory-link-badge.png)

**What the linked badge means:**  
A small inventory icon next to the component name shows its values come from My Components. If you edit any field in that section, the link is removed and the load keeps its own copy of the values.

You can also click the **×** on the badge to unlink without editing anything.

**Auto-update behaviour:**  
When you change a component in My Components, such as a new powder price, every reload still linked to it recalculates right away.

> **Tracking cost changes across batches.** Each journal entry locks in its cost per round when you log it, using the prices at that moment (see [5.2](#52-managing-journal-entries)). Changing a price later doesn't change what past lots cost.
>
> You can still duplicate a load and link the copy to a different inventory item if you want two recipes side by side, for example to compare batches in Cost Analysis. You don't need to do it just to keep old costs accurate.

**Inventory badge in My Ammo:**  
In My Ammo's expanded card, components linked to My Components show a small inventory icon next to their name.

![Screenshot: Expanded ammo card showing inventory link badges on components](./images/inventory-badge-card.png)

---

## 4. Firearms Registry

The **Firearms** tab is your catalog of the firearms you own and shoot. Every firearm here appears in the Range Log's firearm list, so your sessions stay tied to a known gun instead of a typed name. A profile holds the details that matter for load development (caliber, action, barrel length, and twist rate), plus a photo, serial number, price, and the mounted optic.

![Screenshot: Firearms tab showing firearm profiles in card view, grouped by caliber, with caliber filter chips](./images/firearms-overview.png)

### 4.1 Adding a Firearm Profile

Click **Add Firearm** in the top-right corner. The dialog has a **Firearm** section and an optional **Optics** section.

**Firearm**

| Field | Required | Description |
|-------|----------|-------------|
| **Name** | Yes | A name for the firearm, e.g. *Remington 700 SPS*, *Glock 17 Gen 5*. |
| **Caliber** | No | The cartridge it's chambered in, e.g. *.308 Win*, *9mm Luger*, *12 ga*. The list follows the Firearm Type. Used for grouping and the caliber filter chips. |
| **Firearm Type** | No | Broad category: **Rifle**, **Handgun**, **Shotgun**, or **Other**. |
| **Action Type** | No | Operating mechanism: **Bolt**, **Semi-Auto**, **Lever**, **Pump**, **Single Shot**, **Revolver**, or **Other**. |
| **Barrel Length** | No | Free text, e.g. *24 in*, *16.5"*. |
| **Twist Rate** | No | e.g. *1:10*, *1:8*. Matters for bullet stability. |
| **Serial Number** | No | For your own records. |
| **Price** | No | What you paid for the firearm. |
| **Photo** | No | Upload a photo (iPhone HEIC photos are converted automatically). It's shown as a thumbnail wherever the firearm appears (see 4.4 and 4.5). Click **Remove** to clear it. |

**Optics** *(optional)*

Fields for the scope or sight mounted on the firearm:

| Field | Description |
|-------|-------------|
| **Manufacturer** | e.g. *Vortex*, *Leupold*. |
| **Model** | e.g. *Razor HD Gen III*. |
| **Type** | **Scope**, **Red Dot**, **Holographic**, **Prism**, **LPVO**, **Iron Sights**, or **Other**. |
| **Magnification** | Free text, e.g. *4.5-27x56*, *1x*. |
| **Focal Plane** | **FFP** or **SFP**. |
| **Reticle** | Free text, e.g. *EBR-7C MOA*, *TMR*. |
| **Turret Units** | **MOA** or **MRAD**. |
| **Zero Distance** | Free text, e.g. *100 yd*. |

The Optics section starts closed; click it to open. It opens by itself when you edit a firearm that already has optic details. Leave it blank if there's no optic, and the app hides optics for that firearm.

**Notes**

Any other reference: known issues, purchase date, etc.

Click **Save**. The firearm shows up in the list and in the Range Log's firearm list right away.

![Screenshot: Firearm form dialog showing the Firearm section (Name, Type, Action, Caliber, Barrel, Twist, Photo, Serial, Price) and the Optics section (Manufacturer, Model, Type, Magnification, Focal Plane, Reticle, Turret Units, Zero Distance)](./images/firearm-form-dialog.png)

### 4.2 Managing Firearm Profiles

Click a card to edit it. On a card, the action buttons appear when you hover over it. In table view they're always in the row. These are the actions:

| Button | Action |
|--------|--------|
| ✏️ Edit | Opens the profile for editing. If you rename the firearm, its past Range Log sessions follow the new name. |
| 📦 Archive | Retires the firearm without deleting it. Becomes **Restore** on an archived firearm. See below. |
| ⋯ More | **Delete** removes the profile for good. Past Range Log sessions keep the firearm's name. |

You're asked to confirm before deleting.

**Archiving firearms**

Sold a rifle or put one away for good? Archive it to keep its record without cluttering the list. You'll be asked to confirm. Archived firearms are hidden from the list, the Range Log's firearm list, the Target Generator's firearm list, and the **Dedicated Firearm** list on brass. Past range sessions keep their firearm, and brass already dedicated to it stays linked. A saved target sheet that already names an archived firearm keeps it.

When anything is archived, the count under the page title ends with an **"N archived hidden"** link, and each caliber group shows **"N archived"**. Click either to show archived firearms, and click **hide archived** to hide them again. Archived cards are dimmed and tagged **ARCHIVED**; table rows get a red edge and an **Archived** tag. Click **Restore** to make one active again.

### 4.3 Filtering and Searching

**Caliber filter chips**

When at least one firearm has a caliber, **caliber filter chips** appear below the page header, each with a count. Click a chip to show that caliber; click it again to clear it. You can turn on several chips at once.

![Screenshot: Firearms tab caliber filter chips with two chips active, narrowing the visible profiles](./images/firearms-caliber-chips.png)

**Search**

The **Search** box filters by name, caliber, type, action, serial number, optic make and model, and notes. The count below the title shows how many match.

Search and chips work together: the list shows the firearms that match both.

### 4.4 Card and Table Views

The **Cards** / **Table** buttons switch the layout. The tab remembers your choice. Click the small arrow at the left of a caliber group to collapse it.

**Card view** (default): each firearm is a compact tile. The header shows its photo (or a firearm icon), the name, and the type and action, e.g. *Rifle · Semi-Auto*. The body leads with the rounds fired: the rounds logged with this firearm in the Range Log, and the date you last shot it. Below that, a small grid shows only the fields you filled in: Barrel, Twist, Price, Optic, and Serial. Long notes are shortened; hover over the note to read it all.

**Table view**: one row per firearm, with columns for Name (with its photo), Type, Action, Barrel, Twist, Optic, and Fired (rounds and last range date). Serial number and price are on the card. Notes show as a short preview under the name; hover over it to read it all. On a narrow screen the table scrolls sideways and the Name column stays in view.

**Optic**: on a card, the Optic entry shows the optic's name, or its type when no make or model is set. In the table, a scope icon appears in the Optic column. Hover over either to see the manufacturer, model, type, magnification, focal plane, reticle, turret units, and zero distance.

**Photo thumbnails**: hover over a firearm's thumbnail to see its full datasheet (see 4.5).

In both views, profiles are grouped by caliber. Firearms without a caliber appear in an **Uncategorized** group at the bottom. If every firearm is archived, the page says so and offers a button to show them.

![Screenshot: Firearms tab table view showing rows grouped by caliber, with Optic column and notes preview under the name](./images/firearms-table-view.png)

### 4.5 Firearm Datasheet

Hover over a firearm's photo thumbnail, in card or table view, to open its **datasheet**: the full photo, name, Type and Action badges, Barrel, Twist, Serial, and Price, the **Optics** section (if set), and Notes. It's read-only. Move the pointer away to close it.

![Screenshot: Firearm datasheet popup showing photo, badges, specs, Optics section, and notes](./images/firearm-datasheet.png)

---

## 5. Reloading Journal

The **Journal** tab is the heart of the app. Each time you sit down at the press, add an entry with the load, the number of rounds, and the date. Each entry gets the next **lot number**, ready to print on a box label. Over time, the journal becomes a searchable history of every batch you've pressed.

![Screenshot: Journal tab showing the session list, add row at the bottom, and the summary panel](./images/journal-overview.png)


### 5.1 Logging a Session

Click **Log Entry** at the top right of the entries card. Fill in:

| Field | Description |
|-------|-------------|
| **Date** | The date of the session (defaults to today). Required. |
| **Load** | Select from your Active or In Development reload entries. Required. |
| **Qty** | Number of rounds produced. Required. |
| **Charge override** | Optional. Only if this batch used a different charge than the recipe. Overrides are highlighted in the journal row. |
| **COAL override** | Optional. Per-lot cartridge overall length if it differs from the recipe. |
| **Brass override** | Optional. The brass you used, if different from the recipe. |
| **Powder / Primer / Bullet / Brass lot** | Optional. The manufacturer lot codes of the components you used. New entries fill these in from the load's linked components in My Components (see [3.1](#31-adding-a-component)); change them if you used a different lot. Picking a different brass fills in its lot. |
| **Notes** | Optional, e.g. seating depth. |

The next lot number is shown at the top of the dialog and assigned when you save. Click **Save Entry**; the new entry appears at the top of the list.

For a shotshell load, COAL and CBTO are hidden, **Brass override** becomes **Hull override** (picked from your hulls), and the lot fields become powder, primer, shot (or slug), wad, and hull.

Component lots only fill in automatically for new entries. Older entries stay blank, since today's lots may not be the ones you used then; edit an entry to add them if you know them.

![Screenshot: journal edit dialog showing the charge, COAL, and brass override fields](./images/journal-editor.png)


**Starting lot number**  
At the top of the summary panel (when expanded) you can set the **Starting lot #**. The next lot number is always the first unused number at or above it. To start a new series at 100, for example, set it to 100. Lot numbers never repeat: if a number is taken, the next free one is used. Use it to continue a numbering you kept elsewhere, or to start a new series for a new project or caliber.

### 5.2 Managing Journal Entries

The search, the caliber filter, **Starred** and **Show archived** stay set when you switch tabs. They clear when you clear them, or when the app restarts. **View in Journal** from another tab shows just that lot; when you leave, your own search and filters come back.

Click the ammo's name in a row to open its **Data Sheet** (see [2.3](#23-managing-ammo-entries)). Close it to carry on where you were, or click **Show in My Ammo** to go to that ammo in My Ammo, where it's briefly outlined.

Each entry row has action buttons on the right:

| Button | Action |
|--------|--------|
| ☆ Star | Marks the entry as a reference lot (starred entries show a coloured accent) |
| 🎯 Log to Range Log | Opens a short dialog to log rounds fired from this lot today. Shown on lots with rounds left. |
| ✏️ Edit | Opens the entry for editing; the lot number is fixed and cannot be changed |
| 🖨 Print | Opens the label print dialog pre-filled with the lot number and quantity |
| 📦 Archive | Moves the entry out of the main list. Nothing is lost, and you can restore it any time. |
| ⋯ More | **Duplicate** copies the entry with the next lot number and the same component lots, handy for pressing another batch at the same settings. **Delete** removes it for good. |
| 📦 Deduct from stock | Shown only when the load has a linked component with stock set. See below. |

**Logging a lot to the Range Log**

Click 🎯 **Log to Range Log** on a lot to record rounds fired today. Enter the **Rounds fired**, then check the **Firearm** and **Distance**. Both start from the last session that used this load. The firearm list shows only firearms of the same caliber. You can't log more rounds than the lot has left.

**Deducting inventory stock from a journal entry**

When a reload is linked to components that have **Stock on hand** set, an inventory icon appears on the journal row. Click it to take the lot's usage out of stock:

| Component | Amount deducted |
|-----------|----------------|
| Powder | Weight used: `(rounds × charge in grains) ÷ 7000` lb, or `(rounds × charge in grams) ÷ 1000` kg for metric. A charge override is used if the entry has one. |
| Shot | Weight used: `(shells × payload in oz) ÷ 16` lb, or `(shells × payload in grams) ÷ 1000` kg for metric. |
| Primer, Wad | 1 per round (`quantity`) |
| Bullet, Slug | 1 per round (`quantity`) |
| Brass, Hull | 1 per round (`quantity`). If the entry has a **Brass** or **Hull override**, the item is matched by name. |

After deducting, the button becomes a **✓ Stock** badge. Click it to put the stock back, for example to fix a mistake.

If you **edit** an entry that already had stock deducted and change the round count, charge override, or brass override, the app puts back the old amount, deducts the new one, and re-locks the cost (see below).

Stock deduction is not available for archived entries.

**Cost is locked in when you log an entry**

Component prices change: last year's powder price isn't today's. So each lot's cost per round is **frozen when you log it**, using the prices at that moment. Changing a price in My Components afterward doesn't change what the lot cost. This happens for every entry, whether or not you use Deduct from Stock. The **Cost Summary** panel shows these locked-in costs, and hovering over a lot's **✓ Stock** badge shows its rate.

Changing only an entry's quantity keeps its rate. Changing its load, charge override, or brass override recalculates the rate at today's prices.

This only affects how past lots are *recorded*. **Cost Analysis** (section 9) always uses today's prices, because it answers "at current costs, how many rounds until my equipment pays for itself?", not "what did I spend?"

If you used the app before this feature, your existing entries are locked in the first time you open the Journal, at the prices current then. The app has no record of what you paid earlier.

**Component lots**
Entries with component lots show a tag icon in the Notes column. Hover over it to see the powder, primer, bullet, and brass lots used for that batch.

![Screenshot: journal entry row showing all action buttons (star, edit, duplicate, print, archive, delete) and the Remaining Rounds column](./images/journal-entry.png)

**Remaining Rounds column**
The **Remaining** column shows how many rounds of each lot haven't been fired. It comes from the Range Log: each time you log rounds from a lot, the count goes down. When every round is accounted for, the lot is marked **Depleted**. You always know what's left on the shelf without keeping a separate count.

Depleted lots are shown by default. Click the **depleted filter** button in the header (the empty box) to hide them. The page description then ends with an **"N depleted hidden"** link. Click it, or the button again, to show them. The app remembers your choice.

**Archiving and restoring entries**
Click **📦 Archive** to move a lot out of the active list without deleting it. Archived entries stay in your history and still count in the Journal statistics, but their unfired rounds no longer count toward the load's stock in My Ammo. When any entries are archived, the page description ends with an **"N archived hidden"** link. Click it (or the archive filter button in the header) to show them, and click **hide archived** to hide them again. Archived rows are dimmed and tagged **Archived**. Click **Restore** on a row to make it active again.

Use the **Search** box to filter entries by lot number, date, load name, caliber, brass, notes, or component lot. For example, search a primer lot code to list every batch pressed with it.

When your journal holds more than one caliber, a **caliber filter** appears next to the search box. Pick a caliber to show only its lots, or **All calibers** to clear it. It works with search and the starred, depleted, and archived filters, and **Select all** for batch printing only picks the entries shown.

**On phones and tablets**
On narrow screens, each entry stacks its lot, date, load, quantity, remaining rounds, and notes, with the action buttons alongside. Charge, COAL/CBTO, brass, and fired count are hidden; open the entry to see them.

### 5.3 Printing a Lot Label

Click **Print** on any journal entry. The label dialog opens with **LOT** and **QTY** filled in. Check the label and print it.

If the entry changes the recipe's charge, COAL, CBTO, or brass, those values print in **blue**, so they stand out on the box. The preview shows them in the same blue, on a white label like the one you'll print.

You can review and change every field before printing:

- **Load name and caliber**, taken from the linked reload entry
- **LOT**, pre-filled with the entry's lot number
- **QTY**, pre-filled with the number of rounds logged
- All other label fields (powder, primer, bullet, brass, COAL, notes) are pulled from the load definition

You can also print from any card in **My Ammo** with its print button. LOT and QTY are then left blank.

While a load has an open charge workup (see [2.5](#25-charge-workup-load-development)), labels printed from My Ammo leave the charge blank, so you can write it in. Labels printed from the Journal always show the lot's charge.

![Screenshot: print label dialog showing LOT and QTY pre-filled from a journal entry.](./images/label-print.png)

To print several labels at once, tick the checkbox at the start of each journal row you want, then click **Print N Labels** at the top of the list. The dialog previews each selected label on the left, three across like the label sheet, with changed values in blue. On a smaller window the previews show two across, or one. On the right, pick the number of copies of each, the fields to print, and where to start on the sheet.

### 5.4 Journal Statistics

The **summary panel** on the right of the Journal tab shows:

- **Rounds by Load**: total rounds produced for each reload, sorted by volume
- **Total cost per load**: rounds multiplied by the cost per round for that load
- **Grand total rounds** and **grand total cost** across all entries

These totals update as you add entries. Each lot is costed at its locked-in rate (see [5.2](#52-managing-journal-entries)).

---

## 6. Range Log

The **Range Log** is where you record what happens after the ammo leaves the bench. For each range trip, add a session: pick the firearm, enter the date and distance, then list each lot you fired with its round count and notes. Lots can come from the Reloading Journal, reload batches you enter by hand, or factory ammo. Over time it becomes a searchable record linking every range trip to the lots and recipes you shot.

![Screenshot: Range Log tab showing the session list](./images/range-log-overview.png)

### 6.1 Logging a Range Session

For a quick entry with one load, use 🎯 **Log to Range Log** on factory ammo in My Ammo (see [2.3](#23-managing-ammo-entries)) or on a lot in the Journal (see [5.2](#52-managing-journal-entries)).

Click **+ Log Session** at the top of the Range Log. Fill in:

| Field | Description |
|-------|-------------|
| **Date** | The date of the range trip (defaults to today). Required. |
| **Firearm** | Pick one from the **Firearms** tab (see [Section 4](#4-firearms-registry)), or type a new name. Required. A new name is added to the Firearms tab as a basic profile you can fill in later. |
| **Distance** | The distance at which you shot, with a unit selector (yd / m) |
| **Temperature / Wind** | Optional session conditions |
| **Notes** | Optional: conditions, impressions, or anything else |

Then add one or more **lots** under **Lots fired**. Each lot row has three modes:

| Mode | When to use |
|------|-------------|
| **From Journal** | Ammo you logged in the Reloading Journal. Pick the lot; charge and COAL fill in. Rounds start at the lot's unfired count, and you can't log more than that. Depleted lots aren't listed. |
| **Reload** | A reload batch you didn't log in the Journal. Enter an optional lot number, pick the recipe, and override charge or COAL if needed. |
| **Factory** | Factory ammo, picked from your factory entries. There are no charge or COAL fields. If the entry tracks [stock](#22-adding-a-factory-ammo-entry), the list shows the rounds available and you can't log more than that; empty entries aren't listed. Entries without stock tracking have no limit. |

![Screenshot: Range Log add/edit form showing the lot mode toggle (From Journal / Reload / Factory) and lot entry fields](./images/range-log-add-form.png)

For every lot you can also record how it performed:

| Field | Description |
|-------|-------------|
| **Rounds** | Number of rounds fired from that lot |
| **Avg fps** | Average muzzle velocity |
| **ES** | Extreme spread (fps) |
| **SD** | Standard deviation (fps) |
| **Group** | Group size with unit (in / cm / MOA / MIL) |
| **Shots** | Number of shots in the group |
| **Cold bore** | Cold bore rounds fired |
| **Fouling** | Fouling shots fired before recording |
| **Shot string** | Optional. Each shot's velocity from your chronograph, separated by commas or spaces, e.g. *2810, 2815, 2798*. Or click **Import CSV** to load a Garmin Xero export. See below. |
| **Notes** | Per-lot observations |

**Entering a shot string**
Paste the shot string from your chronograph and the app works out **Avg fps**, **ES**, and **SD** for you. Those three fields are then locked so they always match the shots. SD is worked out over all the shots (population SD), the same way the Garmin Xero does. Sessions saved before 2.18.3 keep their SD until you edit them. Clear the shot string to type the numbers yourself. The shots are saved with the session. The session's range report shows them as a chart with the average and spread.

**Importing from a Garmin Xero**
Export the session from the Garmin Xero app as a CSV. Then click **Import CSV** next to the shot string and pick the file. The speed of every shot fills the shot string. Speeds are converted to fps or m/s to match your unit setting. Importing adds the shots after the ones already in the field, so you can import several files for one lot. If every shot in the file is already there, nothing is added and a note says so. If the file has no shot table, a message says so and the field is left as it was.

**Charting a shot string**
Once a lot has a shot string, a **Chart** button appears next to **Import CSV**. Click it to open the chart. It plots every shot in order, with the average as a blue line, a shaded band for ±1 SD around it, and dashed lines at the minimum and maximum. Above the chart you see the shot count, Avg, Min, Max, ES and SD. Hover over a point to see that shot's speed and how far it is from the average.

Use the **⧉** button on a lot row to copy it when you fired several similar lots. At least one lot needs ammo selected before you can save.

Click **Save Session** when done.

**Unit system**
The **Imperial / Metric** toggle in the page header switches how velocity, group size, and distance are shown in the Range Log (including the form) and the Target Comparison table. Both places share the setting, and it's remembered. Only the display changes; your recorded numbers stay as entered.


### 6.2 Managing Range Sessions

Sessions are listed newest first. The search, the starred filter and the firearm or load you pick in the statistics stay set when you switch tabs. They clear when you clear them, or when the app restarts. Each lot chip in the row shows the average speed and group. A lot with a shot string also shows a tiny line of its shots before the speed; hover over the chip to see how many shots. Click a chip to open its ammo's **Data Sheet**; **Show in My Ammo** takes you to it in My Ammo. Click a row to open its **range report** (see below). The report shows every lot in full: its ammo, velocity, shot string and target.

**Best group marking**: for each firearm, the lot with the smallest group gets a small gold bullseye on its lot badge. It moves automatically when you log a better group.


Each session row has action buttons on the right:

| Button | Action |
|--------|--------|
| ★ Star | Marks the session as a reference (see [Starring Sessions](#63-starring-sessions)) |
| ✏️ Edit | Opens the session for editing, including adding and removing lots |
| 🎯 Target | Opens the linked target in the Targets tab. When the session has several targets (for example one per lot), it opens a menu to pick one. Shown only when a target is linked. |
| ↗ Journal | Opens the Journal at the session's lot. Shown only when a lot came from the Journal. With several, it opens the first. |
| Range report (a page with a chart) | Opens the range report (see below). It lights up when you point at the row, since clicking the row opens it too. |
| ⋯ More | **Print report** opens the range report, ready to print. **Duplicate** copies the session, handy for regular outings with the same firearm at the same place. **Delete** removes the session and all its lots for good. |

**Range report**

The range report sums up one session on a single page. It opens in a dialog, drawn exactly as it prints. Click **Print Report** to print it.

At the top: the firearm and its specs, the date, distance, rounds, conditions and session notes. Then one card per lot:
- The load name, with its lot number, type (Reload or Factory) and status.
- Average velocity, SD, ES and group size. The average shows how sure it is: *± 7.8 fps at 95%* means the true average is very likely within 7.8 fps.
- **Lot ammo**: the recipe used for this lot, with ✱ next to values changed from the recipe. Next to it: when the lot was pressed, its size, and the rounds fired today. Range, Journal and load notes follow.
- **Velocity**: pick the view with the **Velocity** switch at the top of the dialog. **Per shot** plots each shot in the order fired, which shows drift, such as speed climbing as the barrel heats. **Distribution** shows one dot per shot along the speed axis, which shows how the speeds spread. Both show the average as a line and one SD either side as a shaded band. The speeds are listed below, numbered in the order fired. The report prints the view you picked.
- **Target analysis**: when a target analysis is linked to the lot, the same layout as the target report (see [7.1.8](#718-printing-a-target)). The photo is drawn exactly as Target Analysis shows it, with its stats table and scale, and sits on the left. Beside it: the extreme spread in large type, where the group hit, and the target's details. The full group statistics follow.

The switches at the top of the dialog change the report, and it prints as you set it:
- **Units**: **Imperial** or **Metric**. It starts at the Range Log setting, and a change here becomes the Range Log setting too. It converts everything at once: velocities (fps or m/s), distances (yd or m), and groups (in or mm/cm, MOA or MIL). Targets are measured again in the chosen units, whatever units they were saved with.
- **Highlight**: which group figure leads, the size on paper (**Inches** or **mm / cm**) or the angle (**MOA** or **MIL**). The other one follows in grey. It applies to the Group tile, the target summary and the statistics.
- **Velocity**: **Per shot** or **Distribution**, see above.
- **Include target photos**: untick it to leave the photos out.

The app remembers your **Units**, **Highlight** and **Velocity** choices for next time. **Highlight** is shared with the other reports and the Performance tab.

Offsets read as a size and a direction, e.g. *1.09 MIL low*. A long report shrinks to fit one page when printed.

Use the **Search** box at the top of the page to filter sessions by firearm, date, lot number, or load name.

### 6.3 Starring Sessions

Click the **star** (☆ / ★) on a session row to mark it as a reference. Starred sessions get a coloured left edge.

Starring a session also **stars the journal lots** it used in **From Journal** mode, so your best lots are flagged in the Journal too.

Click the **starred filter** (☆) in the page header to show only starred sessions, handy when you're choosing what to press again.

![Screenshot: Range Log with starred sessions highlighted and the starred filter button active](./images/range-log-starred.png)

### 6.4 Range Log Statistics

The **statistics panel** at the top of the Range Log sums up your sessions. When you search or pick a firearm, it sums up only the sessions in view. Click the bar to expand it.

![Screenshot: Range Log statistics panel expanded, showing KPI tiles and Rounds by Load cards with fps, SD, and group data](./images/range-log-stats.png)

The panel has two sections:

**Key Performance Indicators**: a row of summary tiles across the top:

| Tile | Meaning |
|------|---------|
| **Sessions** | Number of range sessions logged |
| **Rounds Fired** | Total rounds fired across all sessions |
| **Firearms** | Number of distinct firearms used |
| **Best Group** | Smallest group recorded, in inches. Click it to jump to that session. |
| **Starred** | Number of starred sessions (shown once you have at least one) |

**Rounds by Load**: a scrollable row of cards, one per distinct load or factory entry. Each card shows:

- Load name and caliber, with total rounds fired
- Average fps and average SD (if velocity data was recorded for that load)
- Average group size and best group size (if group data was recorded for that load)

The load with the best (smallest) group **for its caliber** gets the same gold bullseye, so your standout recipe in each caliber is easy to spot. The cards also help during load development: you can see which recipes group best or hold the most consistent velocity.

---

## 7. Targets

The **Targets** tab has two sub-tabs:

- **Target Analysis**: upload a photo of your target, set the scale, mark the impacts, and get group statistics right away (extreme spread, mean radius, CEP50, windage and elevation offset, and more). If you shot several loads at the same aiming point, put the impacts in colour-coded groups to compare each load.
- **Target Generator**: design and print your own target sheets: scoring rings, colours, sizes, several targets per page, grid overlays, and load and firearm details for each target.

![Screenshot: Targets tab showing the Target Analysis and Target Generator sub-tab buttons](./images/targets-subtabs.png)

---

### 7.1 Target Analysis sub-tab

![Screenshot: Targets tab, target list panel, annotated image canvas, and configuration/statistics sidebar](./images/targets-overview.png)

The Target Analysis sub-tab has three panels:
- **Left**: your saved targets, each with a thumbnail, name, date, shot count, and best group.
- **Centre**: the canvas where you upload the image and place or review impacts.
- **Right**: the Configuration panel (calibration, bullet size, distance, notes, and range session link) and the Statistics panel.

> **Unsaved changes.** Changes are kept only when you click **Save**. If you leave a target with unsaved changes, you're asked to confirm. Click **Discard & Leave** to lose them, or **Cancel** to stay. Opening another target, starting a new one, opening an aggregate, and changing tabs all count as leaving. A blank new target you haven't changed closes without asking. Closing the app or reloading the page doesn't warn you, so save first.

#### 7.1.1 Creating a Target Record

Click **+ New** at the top left. A blank record opens, using your Imperial or Metric setting. Give it a name and date in the toolbar above the canvas.

Each target in the list shows:
- A thumbnail of the photo (or a placeholder if there isn't one yet)
- The target name and date
- Shot count and best group size

Click **☆ / ★** on a target to mark it as a reference. Click 🗑 **Delete** to delete it (you'll be asked to confirm).

#### 7.1.2 Uploading and Calibrating the Image

**Uploading**

Click the upload area in the centre (or drag an image onto it) to load your target photo. JPEG and PNG are supported. The image is stored with the rest of your data and included in exports.

![Screenshot: Target canvas area showing the upload drag-drop zone before an image is loaded](./images/targets-upload-zone.png)

**Calibrating**

Before placing shots, set the scale so the statistics are in real units:

1. Choose **Ref** in the toolbar.
2. Click one end of a known distance on the target (e.g. one edge of a printed grid square).
3. Click the other end.
4. In the **Configuration** sidebar, enter the real-world distance between those two points and choose the unit (in / cm / mm).

To adjust a reference point, drag it. With **Ref** chosen, a click moves the closer of the two points. All statistics update whenever the calibration changes.

> **Tip:** Use a printed grid square, a ring of known diameter, or any other feature you can measure. Note the measurement before the session so it's ready when you upload the photo.

**Configuration panel fields**

The panel has four headings: **Units** (measurement system, angular unit, click value), **Setup** (image, calibration, bullet diameter, shot distance), **Range session** (linked session, its lot, and CBTO/COAL), and **Notes**.

| Field | Description |
|-------|-------------|
| **Calibration reference** | The two reference points and their real-world distance |
| **Bullet diameter** | Diameter of the bullet, in inches or mm. Used to measure ES and group size from the outer edges of the holes instead of their centres |
| **Shot distance** | The distance the target was shot at. Used to show MOA / MIL values |
| **Measurement system** | Imperial (inches) or Metric (centimetres) for linear statistics |
| **Angular unit** | MOA or MIL for angular statistics |
| **Click value** | Your scope's adjustment per click, in the angular unit. Used to work out how many clicks move your point of impact onto your point of aim |
| **Notes** | Optional free-text notes for this target |
| **Linked session** | Optional link to a range session (see [Section 7.1.7](#717-linking-to-a-range-session)) |
| **CBTO / COAL** | Read-only. Shown once the target is linked to a reload lot: the lot's CBTO, or COAL if there's no CBTO. Not shown for factory ammo. |

![Screenshot: Target Analysis configuration sidebar showing calibration, bullet diameter, shot distance, and measurement system fields](./images/targets-config-sidebar.png)

#### 7.1.3 Marking Impacts and Point of Aim

**Placing shots**

Choose **+ Impact** in the toolbar, then click each bullet hole. Each click places a numbered marker, in the order you place them.

To move a marker, drag it. The statistics update when you let go. Dragging doesn't work while the Pan tool is on, because it moves the image instead.

To remove a marker, right-click it or tap it with two fingers on a trackpad. You can also click it to select it, then press **Delete** or **Backspace**.

**Placing shots automatically**

**Auto Place** finds the bullet holes for you. It stays disabled until you set the reference points.

1. Calibrate the image and enter the bullet diameter (see [Section 7.1.2](#712-uploading-and-calibrating-the-image)).
2. Zoom and pan until the shots you want are on screen. Auto Place looks only at what's visible.
3. Click **Auto Place**. A ring over the image shows the progress. A large photo can take about 20 seconds.
4. Check the result, then click **Save**.

For best results, the holes should contrast with the target. Put a dark background behind a light target, and a light background behind a dark target.

What to expect:

- Each hole gets a numbered marker. The numbers don't show firing order.
- Running it again won't mark the same hole twice.
- A hole cut off by the edge of the screen is skipped, so zoom out if you want it included.
- Shots go into the selected group. If there are no groups yet, Group 1 is created. The button is disabled on the **All** tab when you have groups, and on the **Agg.** tab.
- For a sheet with several targets, zoom to one target and select its group. Then repeat for the next one.

**Ragged holes**

If a hole may hold more shots than Auto Place marked, it draws a dashed amber circle around it. A message above the image tells you how many there are.

Click inside a circle to add a shot. Click **✕** on the message to remove the circles. They aren't saved or printed.

> **Always check the result.** Auto Place can miss shots, mostly in tight groups, and a target with no circles can still be missing some. It can also mark something that isn't a shot.

**Setting the point of aim**

Choose **Set POA**, then click the point you aimed at (usually the centre of the bullseye). Windage, elevation, and POI distance are measured from this point.

If no point of aim is set, the group centre is used instead, so offsets show each shot's distance from the group centre.

To remove the point of aim, click **Clear POA**.

![Screenshot: Target canvas with numbered impact markers, POA marker, and toolbar mode selector buttons](./images/targets-canvas-impacts.png)

**Toolbar modes**

| Mode button | Function |
|-------------|----------|
| **+ Impact** | Click on the canvas to place a new numbered impact |
| **Set POA** | Click to place or move the point of aim marker |
| **Ref** | Click to place the two reference points for calibration |
| **Pan / Zoom** | Drag to pan the canvas; use the zoom buttons or scroll wheel to zoom in and out |

Next to the modes is the **Auto Place** button, described above. The toolbar also has **Zoom In**, **Zoom Out**, and **Fit**, and a **Print** button (see [Section 7.1.8](#718-printing-a-target)). Buttons are grouped: modes on one band, view tools (pan, zoom, crop, rotate) on another, and Export, Print, and Save on the right.

#### 7.1.4 Statistics Panel

The **Statistics** panel in the right sidebar shows metrics for the current view: all shots, one group, or the aggregate. You can collapse it. Values line up in one column across all sections. Hover over a value for a short explanation of what it measures.

A table in the bottom-right corner of the image shows the key numbers too. It lists the distance, extreme spread, enclosing circle, mean radius, 2σ and R95 radius, 2σ ellipse, width, and height. Each value shows in your length unit, MOA, and MIL. A line sample next to each row matches the overlay drawn on the target.

To move the table, drag it. Its corners turn orange when you hover over it. Each target keeps its own spot, so you can place it clear of the group. Click **Save** to keep the new spot. Prints use the same spot. On paper the table is white with dark text, and a little larger, so it stays readable when the photo is shrunk to fit the report. Its corners are rounded on screen and on paper.

Flyers are marked with a red triangle around the shot.

With 5 or more shots, a light blue **2σ ellipse** appears around the group. Like the 2σ circle, it should hold about 86% of future shots. Unlike the circle, it follows the shape of the group. A long, tilted ellipse means the shots string along that line. The table shows its long and short sizes.


![Screenshot: Target canvas with the stats table and a flyer marked by a red triangle](./images/targets-canvas-stats-table.png)

![Screenshot: Target Analysis statistics panel showing shot count, extreme spread, mean radius, CEP50, windage and elevation offset rows](./images/targets-stats-panel.png)

#### Group geometry

These describe the size and shape of the group.

| Statistic | What it measures |
|-----------|-----------------|
| **Shots** | Number of impacts counted in this view |
| **Extreme Spread (ES)** | The distance between the two farthest-apart holes, centre to centre (or edge to edge when bullet diameter is set). The most common group-size measure. It's a **diameter**. Smaller is better. |
| **Smallest Enclosing Circle Ø (SEC)** | The diameter of the smallest circle around all the holes. ES depends only on the two worst shots; SEC reflects the whole group. It's always ≥ ES. |
| **Mean Radius (MR)** | The average distance from each shot to the group centre. Because it uses every shot, a single flyer affects it less than ES. It's a **radius** from the group centre. |
| **Figure of Merit (FoM)** | The average of the horizontal and vertical spreads. A quick check of whether the group is roughly round. |
| **Horizontal Spread / Vertical Spread** | The width and height of the group. A group much taller than it is wide points to vertical stringing. |
| **Horizontal SD / Vertical SD** | Standard deviation on each axis. A low vertical SD with a high vertical spread means the outlying shots sit at the extremes, a classic sign of inconsistent muzzle velocity. |
| **Radial SD** | Standard deviation of each shot's distance from the group centre. Low means the shots sit at similar distances from the centre. It isn't the σ used below. For a normal group it's about 0.66 σ. |
| **Max Radial Deviation** | Distance from the group centre to the farthest shot. |
| **Vertical String Ratio** | Vertical spread divided by horizontal spread. Above 1.5 it's highlighted as a stringing warning: the group is much taller than wide, often from inconsistent velocity, trigger timing, or recoil control. |

#### Probabilistic statistics

These use a statistical model to estimate where future shots will land if you keep firing this load. They need at least 5 shots, because smaller samples aren't reliable.

The model is the **Rayleigh distribution**. It fits a 2D impact pattern when horizontal and vertical errors are independent and similar in size, which is reasonable for a well-centred, accurate load. All values here are **radii** from the group centre, not diameters.

> **Radius vs diameter.** ES is a diameter (the full spread between two holes). CEP50, R95, and the sigma radii are radii (distance from the centre). So if R95 = 2.5 in, its circle is 5 in across, which should be larger than ES for a well-modelled group.

The scale parameter **σ** is estimated from your shots with σ = √(Σrᵢ² / 2n), where rᵢ is each shot's distance from the centre and n is the number of shots. Every value below comes from this σ.

| Statistic | What it means |
|-----------|--------------|
| **CEP50** | Circular Error Probable at 50 %: the radius around the group centre that should hold *half* of your future shots. Think of it as the median accuracy radius. Smaller is better. Value = σ × 1.177. |
| **R95** | The radius that should hold 95 % of future shots: everything but rare outliers. Value = σ × 2.448. |
| **2σ radius** | The circle that should hold about 86.5 % of future shots. Shots outside it count as **Flyers (>2σ)**. Value = σ × 2. |
| **3σ radius** | The circle that should hold about 98.9 % of future shots. Shots outside it count as **Flyers (>3σ)** and should be rare with a consistent load. Value = σ × 3. |
| **Flyers (>2σ)** | Shots farther from the centre than the 2σ radius (the model expects about 13.5 %). One or two in a 10-shot group is normal; more than two or three suggests an inconsistent load, or that the model doesn't fit well. |

#### Point of impact offset

Where the group centre landed compared with your point of aim. Without a POA, the group centre is used and all offsets are zero.

| Statistic | What it means |
|-----------|--------------|
| **Windage offset** | How far left or right the group centre is from the point of aim, with direction label. |
| **Elevation offset** | How far up or down the group centre is from the point of aim, with direction label. |
| **POI distance** | The straight-line distance from the point of aim to the group centre, combining windage and elevation. |
| **Clicks needed** | The scope clicks needed to move the point of impact onto the point of aim, based on your click value. Positive = right/up; negative = left/down. Hover over the clicks to see the click size used. |

Linear values use the measurement system set in the Configuration panel. Imperial shows inches. Metric shows mm up to 100 mm, then cm. With a shot distance set, MOA or MIL values appear in brackets next to them.

#### 7.1.5 Working with Groups

Groups let you sort the shots on one target by load, charge, or anything else. Each group has its own colour and statistics.

**Creating a group**

Click **+ Group** in the **Groups** section of the sidebar. The new group gets a default name and its own colour. Click the name to rename it.

Click a group to select it. The canvas highlights its shots and the Statistics panel shows its numbers.

**Assigning shots to a group**

New impacts go into the selected group. To move a shot, switch to **Edit** mode, click it, and pick a group from the selector that appears.

**Group colours**

Each group gets its own colour. Its markers, overlays (ES line, mean radius circle), and list row all use that colour, so you can tell the loads apart at a glance.

In the **All** view, the stats table on the photo shows each group in its own column, headed by its colour. With one group, the table is titled with that group's name. Printed reports show the same table.

![Screenshot: Targets canvas with two colour-coded groups and the Groups section in the sidebar showing each group's name and shot count](./images/targets-groups.png)

#### 7.1.6 Aggregate View

When a target has **two or more groups**, view tabs appear above the Statistics panel:

| Tab | Description |
|-----|-------------|
| **All** | Shows every impact in place; statistics treat them as one group |
| **Group name** (one per group) | Shows only that group's impacts; statistics are computed for that group alone |
| **Aggregate** | Moves each group so their centres line up, then stacks them. Statistics show the typical spread of one group, averaged across all groups |

**Aggregate** is handy when you've fired several loads at the same aiming point: it removes the offset between loads and shows only how tight each one is.

**Group comparison table**
Above the tabs, a small table lists every group side by side: shots, extreme spread, mean radius, and windage and elevation offset. It's the quickest way to compare several charges on the same target. Click a row to open that group. A group needs at least two shots to appear.

![Screenshot: Targets view selector tabs showing All, group tabs, and Aggregate; Aggregate tab active with re-centred impact overlay on the canvas](./images/targets-aggregate-view.png)

#### 7.1.7 Linking to a Range Session

In the **Configuration** sidebar, the **Linked session** field (under **Range session**) links this target to a range session. Click it to search your sessions by date, firearm, distance, or lot number. Each session also shows the ammo, its charge, and the date on a second line. Search matches that line too.

Once linked:
- An arrow button next to the session takes you to it in the Range Log.
- The session's ammo, charge, and date show under the field, as in the list.
- The linked lot's **CBTO** (or **COAL** when no CBTO is recorded) appears below the session, and on the printed target.
- In the Range Log, the linked session gets a **target icon**. Click it to come back here.
- **Printing** the linked range session adds this target's image and key statistics automatically (see [Section 7.1.8](#718-printing-a-target) and [Section 6.2](#62-managing-range-sessions)).

![Screenshot: Configuration sidebar session field with a session selected and the navigate button visible](./images/targets-session-link.png)

#### 7.1.8 Printing a Target

Click **Print** in the target toolbar to open the **Target Report**. It's in the same style as the range report and the ammo data sheet, and the dialog shows it exactly as it prints, on one page.

The report includes:
- The target name, date, distance, shot count and the view label (group name or "All Groups"), with your notes.
- A strip with the extreme spread and mean radius, plus the average velocity and velocity SD when the target is linked to a range session.
- **Lot ammo**, when the target is linked to a lot: the recipe with ✱ next to values changed for this lot, when the lot was pressed, its size, the rounds fired, and the range, Journal and load notes.
- **Velocity**, when the lot has a shot string: each shot in order, or the spread of speeds, with the speeds listed below.
- The marked-up target: impact circles, shot numbers, the stats table on the photo, and the group overlays.
- Where the group hit, e.g. *Center hit 0.98 in low, 0.11 in left of aim*, plus flyers and vertical stringing.
- The target's details, and the linked range session: firearm, session date, load, lot and its CBTO (or COAL).
- The full statistics in four columns: group geometry, point of impact, dispersion and probabilistic.

At the top of the dialog, **Highlight** picks whether the length or the angle leads (e.g. inches or MOA). **Velocity** switches between **Per shot** and **Distribution**. The app remembers both choices. **Image opacity** fades the photo so the markings stand out.

With several groups, the active view (All, one group, or Aggregate) is what gets printed.

An **aggregate** prints the same report. It lists its source targets, and when the sources are linked to range sessions it shows their session details. It also shows the **Lot ammo** card when every source fired the same lot, and the **Velocity** card with their shot strings joined together.

> The **range report** from the Range Log also shows each lot's linked target; see [Section 6.2](#62-managing-range-sessions).

![Screenshot: Printed target output showing annotated target image with overlay graphics and key statistics table](./images/targets-print-output.png)

#### 7.1.9 Aggregating Groups Across Targets

The **Aggregate View** (Section 7.1.6) combines groups on one target. To combine groups from *different* targets, for example several loads each shot on its own target, create an **Aggregate**: a saved record listed with your targets.

**Creating an aggregate**
Click **+ Aggregate** above the target list, name it, and pick two or more targets that each have at least one group. Aggregates are listed in their own section above your targets.

**Viewing an aggregate**
An aggregate opens read-only. Every included group is placed on a blank canvas, each centred on itself (like the single-target Aggregate view) and coloured by group, with combined statistics and a scale ruler. Photos aren't shown, only the shots.

You can change two things here:
- **Included Groups**: a checklist of every group in the aggregated targets. Untick a group to leave it out; at least one must stay. Your choice is saved.
- **Imperial / Metric**: the same toggle as elsewhere, also saved.

You can also rename or delete the aggregate (🗑 on its list row). The targets themselves are never changed.

The group comparison table (see [7.1.6](#716-aggregate-view)) appears here too, with each group's shots, extreme spread, and mean radius. Windage and elevation are left out, since the groups are re-centred.

**Stays in sync automatically**
An aggregate doesn't copy data; it reads its targets live. If you add an impact, move a shot, or change a group on any of them, the aggregate shows it the next time you open it. If a target is deleted, the aggregate drops its groups and keeps the rest.

**Printing**
Click **Print** in the aggregate's toolbar. The printout matches a regular target, with a header listing the source targets.

![Screenshot: An aggregate's read-only view showing pooled, color-coded groups from two different targets, the Included Groups checklist, and combined statistics](./images/targets-aggregate-cross-target.png)

---

### 7.2 Target Generator sub-tab

The **Target Generator** lets you design your own printable target sheets. Set the scoring rings, layout, and annotations, then print. Sheets are saved, so you can reprint or duplicate them any time.

Click **New Target Sheet** to open the designer. It has two panels:
- **Left**: the settings for the sheet
- **Right**: a live print preview

![Screenshot: Target Generator sub-tab showing saved sheet cards with ring colour previews, sheet names, and action buttons](./images/target-generator-list.png)

#### 7.2.1 Creating a Target Sheet

Click **New Target Sheet** in the page header to open the designer with a blank sheet.

| Field | Description |
|-------|-------------|
| **Name** | A name for the sheet, e.g. *100 yd Load Workup* or *50 yd Pistol*. Shown on the sheet card. |
| **Page Size** | Letter, A4, or Legal. |
| **Orientation** | Portrait or Landscape. |
| **Columns × Rows** | Number of targets across and down the page (1–4 each). A 2 × 3 layout prints 6 targets per page. |
| **Shape** | Target shape: Circle, Square, or Diamond. |
| **Annotation: Load / Gun** | Two toggles: **Load** prints the load details (lot, components, shots) and **Gun** prints the firearm, distance, and result fields. Turn off both to print a bare target. |
| **Annotation position** | Inside the rings, or below the target. |

Click **Save Sheet** to save or **Cancel** to discard. The **Print** button in the designer header opens the print dialog.

![Screenshot: Target Sheet designer, left configuration panel with sheet settings and ring controls, right panel showing real-time print preview of the target layout](./images/target-generator-designer.png)

#### 7.2.2 Configuring Rings

Each target has concentric scoring rings. Ring 1 is the centre; higher numbers are further out. A target has between **2** and **10** rings.

For each ring, configure:

| Option | Description |
|--------|-------------|
| **Color** | Black, white, red, orange, yellow, green, blue, grey, light grey, or silver. Mix colours for high-contrast scoring zones. |
| **Ring lines** | Turn on to draw a thin line (0.5 mm) between rings, in a colour you pick from the same palette. It separates rings of the same colour and makes scoring edges easier to read. The target's outer edge has no line. |
| **Overall diameter** | The outer diameter of the outermost ring (in inches or mm). |
| **Ring step** | The gap between ring edges, which sets how wide each scoring band is. |

The **in / mm** dropdown switches units; all diameters convert automatically.

The preview on the right updates as you go.

#### 7.2.3 Layout, Page Size, and Grid

**Layout**

Columns and rows set how many targets fit on a page. Use a dense layout (e.g. 3 × 4 = 12 targets) for small pistol targets or load-development series, or 1 × 1 for a single large rifle target.

**Grid overlay**

Turn on **Show Grid** to print a grid over each target, a handy reference for judging point of impact. Set the **grid cell size** in the same unit as the ring diameters. The **crosshair** (centre lines) has its own toggle.

#### 7.2.4 Annotations

When **Load** or **Gun** is on, each target on the sheet gets its own annotation block. A 2 × 3 sheet has six, labelled *Target 1*, *Target 2*, and so on. Fill them in before printing so the details are already on the sheet.

Each annotation has a **mode toggle**:

| Mode | Fields |
|------|--------|
| **Handload** | **Journal Lot** (searchable dropdown from your journal entries, newest first), Firearm, Shots, Distance, Notes |
| **Factory** | Cartridge name, Lot #, Firearm, Shots, Distance, Notes |

Firearm and Shots share a row, right above Distance and Unit.

Group size, average velocity, and SD are **not** entered here, since you won't know them before shooting. They print as blank labelled fields (e.g. *GRP:*, *VEL:*, *SD:*) for you to fill in at the range.

To move an annotation box, drag it in the preview. Its corners turn orange when you hover over it. Inside the target, it moves anywhere. Below the target, it slides left and right. Each target keeps its own spot, and the print matches. Click **Save Sheet** to keep it.

The **Load** and **Gun** toggles control which part of the block prints, so you can print the gun and result fields without the load details, or the other way round. A **DATE** field to fill in prints either way. Text that's too long, like a long firearm name, is shortened with an ellipsis.

**Filling multiple targets quickly**

- **Apply to all**: on the first target. Copies Target 1's annotation to every other target, for sheets where all targets share the load and firearm.
- **Copy prev**: on every other target. Copies the target before it, handy for load-development series that differ in one field.

![Screenshot: Target Sheet designer annotation section showing the Handload/Factory mode toggle, journal lot dropdown, firearm and distance fields, and the Apply to all button](./images/target-generator-annotations.png)

#### 7.2.5 Managing Target Sheets

Saved sheets appear as cards. Each card shows:
- A thumbnail of the printed page, with every target in place
- Sheet name, page size, columns × rows layout, and shape
- **Ring colour swatches** and the last updated date

To change the order, drag a card to a new spot. The app remembers the order. New and duplicated sheets go first.

Each card has three action buttons:

| Button | Action |
|--------|--------|
| ⧉ Duplicate | Copies the sheet with all its settings, handy for a variant with different ring sizes or colours. |
| 🖨 Print | Opens the print dialog without opening the designer. |
| 🗑 Delete | Removes the sheet for good (you'll be asked to confirm). |

Click the card to reopen the sheet in the designer.

![Screenshot: Target Generator sheet list showing saved sheet cards with ring colour swatches, sheet name, layout summary, and duplicate/print/delete action buttons](./images/target-generator-cards.png)

#### 7.2.6 Printing a Target Sheet

Click **Print** on a sheet card, or in the designer, to open the print dialog.

The dialog shows:
- Sheet name, page size, orientation, number of targets, and shape
- A preview of the whole page, scaled down. It's the print page itself, so it shows exactly what prints.

Click **Print Sheet** to send it to your printer. Targets print at true size.

---

## 8. Performance


The **Performance** tab answers one question: *which load shoots best?* It puts every load you have fired side by side, reloads and factory ammo alike, with bars you can compare at a glance.

Open it from the tab bar. You can also jump straight to one load:
- In **My Ammo**, open a load's **⋯** menu and pick **Performance**.
- In the **Range Log** statistics, hover a **Rounds by Load** card and click its Performance button.

The tab then shows just that load. Add more loads, or click **Clear filters** to see them all.

![Screenshot: Performance tab showing the filters, summary bar, best-of tiles, and the load list with velocity, SD, group and mean radius bars, one load opened to show its sessions](./images/performance.png)

### What makes a row

Each row is one load at one charge and one COAL (or CBTO). A ladder test shows one row per charge.

A row gathers every Range Log lot fired with that load. A lot needs its load picked in the Range Log; lots without one are left out.

Groups come from two places:
- **Target photos**: when a target is linked to the lot (see [Section 7.1.7](#717-linking-to-a-range-session)), its measured groups are used.
- **Range Log**: a lot without a target uses the group size you typed in the Range Log. It has no mean radius.

A linked target writes its group size back to the lot, so the same group is never counted twice. Targets not linked to a lot are left out. With no filter on, the note under the list tells you how many. A filtered view doesn't mention them: without a lot they have no load, caliber or firearm to match.

### Filters

Filters combine. Each one narrows the list.

| Filter | What it does |
|--------|--------------|
| **Caliber** | Only loads of that caliber |
| **Firearm** | Only lots shot with that firearm |
| **All / Reloads / Factory** | Reloads, factory ammo, or both |
| **Select loads** | Tick the loads to compare just those. The list stays open, so you can tick several in a row, and the search narrows it. Click a ticked load to untick it. Each picked load shows as a chip on the line below; click × to remove it |

**Clear filters** resets them all. A filter only offers choices that still have results. Your filters stay while the app is open, even when you open a target and come back. They are cleared when the app starts.

### Units

- **MOA / in** (or **MIL / cm**): shows groups as an angle or a size. Angles are the default, so targets shot at different distances compare fairly.
- **Imperial / Metric**: shared with the Range Log (see [Section 6.1](#61-logging-a-range-session)). It sets velocity and group units.

The app remembers both choices. **MOA / in** is shared with the reports' **Highlight** switch.

### Summary bar and tiles

The summary bar counts the loads, sessions, dates, rounds fired and groups measured. When every lot comes from one firearm, it names it.

Three tiles show the best load for each measure:
- **Tightest group**: the smallest average group
- **Lowest SD**: the most consistent velocity
- **Fastest**: the highest average velocity

Click a tile to jump to that load in the list. Its row lights up for a moment. In the list, each winning figure is shown in blue.

When some loads have few groups or few chrono shots, a short note reminds you to read the ranking loosely.

### The load list

| Column | Source |
|--------|--------|
| **Load** | Load name, with bullet, charge and COAL or CBTO below. Factory ammo has a **Factory** badge |
| **Shots** | Chrono shots across the row's lots |
| **Avg fps** | Average velocity, with a bar. Shot strings are joined, then worked out again |
| **SD** | Standard deviation of velocity, with a bar |
| **ES** | Extreme spread of velocity |
| **Group** | Average group size, with a bar |
| **Mean R.** | Average mean radius from the target photos, with a bar |

Each group on a target counts on its own. A target without groups counts as one group.

The thin line over the group and mean radius bars runs from the best group to the worst. On the velocity bar it runs from the slowest shot to the fastest; it needs a shot string. Velocity bars start just under the slowest shot in view, not at zero, so loads of similar speed can be told apart. Filter to one caliber for the clearest picture. When two loads' lines overlap, they are not clearly different yet. The min–max is written under the bar. Hover the bar to see the figures.

All bars in a column share one scale. For SD, group and mean radius, a shorter bar is better.

Click a column header to sort by it. Click again to reverse. The list starts sorted by group, smallest first.

### Seeing each session

Click a row, or its chevron, to see what is behind it. There is one line per target, and one per lot that has no target. Each line sits under the same columns:
- Date and target name (or lot number), with the firearm, distance and how far the group centre landed from your point of aim (when you set one). A group typed in the Range Log says **group entered by hand**.
- Shots, average velocity, SD and ES of its Range Log lot
- Group size and mean radius of each of its groups

Each line ends with three buttons:
- **Target** (a target with an arrow) opens the target in Target Analysis. It only shows when the line has a target.
- **Open** (↗) opens the session in the Range Log.
- **Range report** (a page with a chart) shows the session's range report, the same one the Range Log prints (see [6.2](#62-managing-range-sessions)).

### Printing the report

Click **Print Report** at the top of the tab. A preview opens, in the same style as the other reports. Check it, then click **Print Report** again.

The report prints what you see:
- Only the loads that match your filters, listed as chips at the top
- In the order you sorted them
- In your units, with MOA or inches as you chose

It shows the summary, the three best-of figures and the load list with its bars. Rows holding a best figure are highlighted. A short list shrinks a little to fit one page. A long list prints at full size over several pages, with the column titles on each page.

![Screenshot: Performance analysis full view](images/performance-analysis.png)

---

## 9. Cost Analysis (Break-Even)

**Cost Analysis** compares the running cost of reloading, including your equipment, with buying factory ammo, and shows when reloading becomes cheaper overall.

![Screenshot: Cost Analysis tab: full view](images/cost-analysis.png)

### 9.1 Load Selection

The left column lists your reload and factory entries.

By default, both use **checkboxes**. Check the entries to include in the averages; if none are checked, **all entries of that type are included**. Your selection and round counts are saved.

Retired ammo is hidden from the list. Turn on the **Retired** switch at the top of the panel to see it. Hidden retired ammo still counts in the analysis.

Each entry fits on one line: checkbox, name, and cost per round. In **Rounds** mode a reload shows its name on the first line. Below it you see the rounds you typed, the Journal rounds (the blue **+N**), and the total, then the cost per round. The total cost of those rounds sits on the right, so you can compare loads down the list. Reloads with no rounds are dimmed and show a dash instead of a total. A small thumbnail appears next to the name: the ammo's own photo, or else the photo of a reload's linked bullet (see [3.3](#33-linking-inventory-to-loads)).

Click a load's name to open its details: caliber, COAL/CBTO, and for reloads the powder, bullet, primer, and brass, each with its photo from My Components when it has one (the type icon otherwise). Ammo with its own photo shows it at the top. This is the same dialog you get by clicking a load name in the Journal.

![Screenshot: Load Selection panel with checkboxes](./images/load-selection.png)

For reloads, you can switch to **Rounds** mode with the switch at the top of the panel. In this mode:

- Reloads take a round count instead of a checkbox.
- The reload cost becomes a **weighted average** based on those round counts.
- Factory ammo still uses checkboxes.

![Screenshot: Load Selection panel with costs](./images/load-selection-costs.png)

**Journal integration in Rounds mode**

Rounds you log in the **Journal** are added here automatically. The number next to each reload's input is its *effective total*: what you entered (your pre-journal baseline) plus your journal rounds.

This helps if you were reloading before you started the journal: enter your earlier round count as a baseline, and the journal adds to it. Starting fresh? Leave it at zero.

### 9.2 Equipment Costs

The right column holds your one-time equipment costs (press, dies, tumbler, scale, and so on).

- Type a name and price in the **New item** row and press **Enter** or click **+** to add it.
- Click **✕** to remove an item.
- The running **Total Equipment Cost** is shown at the bottom.

This total is an upfront cost that your per-round savings must pay back before reloading comes out ahead.

Turn off the **Include** switch to leave it out.

![Screenshot: Equipment Costs panel with several items entered](./images/equipment-costs.png)

### 9.3 Reading the Chart & Stats

The **stats bar** in the middle column shows the main values behind the break-even calculation:

| Stat | Meaning |
|------|---------|
| **Avg Reload Cost** | Average cost per round across selected reload entries |
| **Avg Factory Cost** | Average cost per round across selected factory entries |
| **Savings per Round** | Factory average minus reload average |
| **Break-Even Point** | Number of rounds until cumulative savings cover total equipment cost |

In **Rounds** mode, more progress values appear:

| Stat | Meaning |
|------|---------|
| **Reload Rounds Logged** | Total effective rounds (manual baseline + journal) across all reload recipes |
| **Rounds Remaining** | How many more reload rounds are needed to reach break-even |
| **Total Savings So Far** | Savings so far from your reload rounds, minus equipment when **Include** is on |

The **chart** below plots two lines:
- **Reload line**: total spend, starting at your equipment cost and rising more slowly than factory because each round is cheaper.
- **Factory line**: total spend at factory prices, starting at zero.

Where the lines cross is the **break-even point**, marked on the chart. After that, every round you reload saves you money.

In **Rounds** mode, the chart also marks your **current position**, based on your total reload rounds, so you can see how close you are.

If reloading costs more per round than factory, the lines never cross and a warning appears.

![Screenshot: Break-even chart showing the intersection point](./images/analysis.png)

---

## 10. Cost Comparison

**Cost Comparison** lets you pick any mix of reload and factory entries and compare their costs side by side.

![Screenshot: Cost Comparison tab with entries selected](./images/comparison-selection.png)

**Selecting entries**  
Click an entry to select or clear it. Selected reloads are green and factory ammo amber. You can select as many as you like.

Retired ammo is hidden. Turn on the **Retired** switch in the header to show it and include it in the comparison. Hidden retired ammo is left out of the results.

**Reading the comparison**  
With entries selected, you'll see:

- A **bar chart** of cost per round for every selected entry.
- A **cost table** with totals for 50, 100, and 1,000 rounds for each entry.
- A **Difference** section (with at least one reload and one factory entry selected) showing how much cheaper your reload is per round and per 50, 100, and 1,000 rounds.
- An **Average Reload vs Average Factory, by Caliber** table. For each caliber, it averages the reloads and factory ammo you selected, so reloads are only compared with factory ammo of the same caliber. Calibers you selected that have only reloads or only factory ammo are listed below the table.

Use the **Search** box above the selection list to filter by name, caliber, type, or component.

![Screenshot: Cost Comparison: bar chart and difference table](./images/cost-comparison.png)

![Screenshot: Cost Comparison: difference table](./images/cost-break-down.png)

---

## 11. Guided Tour

Click **Tour** in the top navigation bar to start the built-in walkthrough at any time.

The tour highlights the main parts of the app and shows:

- how to add and manage ammo entries
- how to use the inventory and linked components
- how to build and manage firearm profiles in the Firearms Registry
- how to log pressing sessions in the Journal and assign lot numbers
- how to record range sessions in the Range Log and track lot performance in the field
- how to compare reloads and factory ammo
- how to use the break-even analysis
- how to switch between simple selection and reload round-count analysis
- which values to check in the analysis stats cards

You can close the tour at any time. It's meant to help new users find their way.

---

## 12. Settings & About

The top right of the header has an **About** button and a **Settings** button.

**Settings**
- **Follow System Theme**: matches your device's light or dark mode, and switches as soon as the device does
- **Caliber Color Edge**: shows the caliber color as a thin line on the left edge of My Ammo and My Components cards. On by default
- **Currency Symbol**: changes the currency shown across cards, tables, and analysis views
- **Cost Per Round Decimals**: controls how many decimal places are shown for per-round costs

![Screenshot: Settings showing the configuration of the application](./images/app-settings.png)

The app starts in the **dark theme**. With **Follow System Theme** on, it follows your operating system. The theme toggle in the header switches back to manual light/dark mode.

---

## 13. Import & Export

Your whole library can be saved to a file and restored later, or moved to another computer. That includes ammo entries, tax defaults, equipment costs, load selections, components, journal, range log, firearms, and targets, with all photos.

**Exporting**
Click **Export** in the top bar. A `.zip` file with all your data and photos is downloaded.

**Importing**
Click **Import** and choose an exported `.zip` file (or a `.json` file from an older version). A dialog tells you whether a backup will be made first (see Auto-backup below). Confirm to continue. The file's data replaces your current library.

> **WARNING: Import overwrites your current data.** Export first if you want to keep your existing entries, or enable Auto-backup in Settings so a backup is downloaded automatically before every import.

**Auto-backup**
In **Settings**, **Auto-backup on import** downloads a backup `.zip` of your current data before an import replaces it. It's on by default. If you turn it off, imports can't be undone.

**Backward compatibility**
Exports from earlier versions (`.json` files) still import. They don't include target photos, which that format didn't support; everything else is restored.

![Screenshot: Export and Import buttons in the navigation bar](./images/header-tabs.png)

---

## 14. Tips & Notes

- **Your data lives on your device.** Nothing is stored online, so **Export** regularly to keep a backup.
- **Prices drive every cost.** Results are only as good as the prices you enter. Update them when you buy a new batch.
- **Set a realistic brass reuse count.** Most cases last 5 to 10 reloads. A count of 1 treats every case as single-use and inflates your cost per round.
- **Define shared components once.** If several loads use the same powder or primer, add it to My Components and link it. One price update reaches every load.
- **Keep component lot numbers current.** Update a component's **Lot #** when you open a new jug or box. If SD or point of impact suddenly changes, you can trace it to a lot change.
- **Reload stock comes from the Journal.** Rounds count only if they're in a Journal lot and logged with **From Journal** in the Range Log. Log older ammo as a Journal entry so it counts.
- **Factory stock starts from what's on your shelf.** When you start tracking, add the boxes you have now; earlier Range Log sessions don't count. After that, add boxes as you buy them. To fix a mistake, add a negative number of boxes.
- **Brass overrides match by name.** Stock deduction looks for a brass item with exactly the override's name. If the names differ, the brass isn't deducted.
- **Use From Journal for workup lots.** Range results only reach the Charge Workup chart when you log the lot with **From Journal**, not **Reload**.
- **Already reloading before the Journal?** Enter your earlier round count as the baseline in Cost Analysis **Rounds** mode. The Journal adds to it from there.
- **Star your best range sessions.** The starred filter gives you a shortlist of proven loads, and their Journal lots are starred too.
- **Enter the bullet diameter on targets.** ES is then measured edge to edge, the way you'd measure with calipers.
- **Archive instead of deleting.** Lots, components, and firearms you no longer use can be archived. They keep their history and can be restored any time.
