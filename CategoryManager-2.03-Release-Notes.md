CategoryManager 2 no longer depends on the SOGo-Connector: It now works on SOGo-CardDAV books and also on local Thunderbird address books. The SOGo-Connector is only needed to synchronize categories with a remote CardDAV server and does not need to be installed, if syncronization is not needed.
* fix bug, where categories appear empty, if category name contains brackets
* fix category tab of contact-edit-dialog to work outside of address book 
* fix rename/add category dialog not working on some Mac

New features:
* export of vCards of category members (or all contacts)
* import of vCards into a category (or simply into the address book)

*Note:* The translations for FR and ES are incomplete. Help is appreciated!

**Questions? Check out the [F.A.Q section](https://github.com/jobisoft/CategoryManager/wiki/F.A.Q.)!**