# Menus, Profiles and Backups

## Menu editor

The **Menu** tab lists all 159 menu items with a short description. Search by name or
description, or filter by group. **Read all** reads every menu from the radio.

Changed values are highlighted. Nothing is written until you press **Review**: it shows every
change, and **Write to radio** writes them. Every written item is read back to check it.

The program never writes these menus: CAT RATE, CAT RTS, REF FREQ ADJ, EMERGENCY FREQ, the
version menus and RESET (RESET is not even read). Menus are not written while transmitting.

## Profiles

A profile is a set of menu values. SSB, Digi and CW profiles are included. Before applying,
the program shows what will change.

To make your own: filter the menu list to a group, then **Save group as profile** with a name.

## Backups

Before every menu write a backup of all menus is saved. The last 20 are kept, in
`~/.config/ft891ctl/backups` (Linux) or `%APPDATA%\ft891ctl\backups` (Windows).

**Backups** on the Menu tab lists them. **Restore** shows the differences first, then writes
them back.