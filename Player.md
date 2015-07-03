The Player model is used to keep track of information about pool participants (both past and present). We needed a way to keep track of historical pool participants from the spreadsheets without also creating bogus Users for each one. Every pool participant gets a row in the Player model. The pool commissioners can link a registered User to a Player as needed.

* public_name -- String, this is the player's name as it appears in the spreadsheet.
* private_name -- String, this is the player's name as it will appear to registered Users on pool views.

Refer to [Issue #15](../../issues/15).