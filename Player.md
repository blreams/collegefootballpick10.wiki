The Player model is used to keep track of information about pool participants (both past and present). We needed a way to keep track of historical pool participants from the spreadsheets without also creating bogus Users for each one. Every pool participant gets a row in the Player model. The pool commissioners can link a registered User to a Player as needed.

* public_name -- String, this is the player's name as it will appear on public views to non-registered Users. This will be the player's first name and enough letters from their last name to make it unique (ie. Byron, BobM, WilliamMu).
* private_name -- String, this is the player's name as it will appear on private views to registered Users. This will be the player's first and last name and optional digits to make it unique if needed (ie. Byron Reams, Bob Miller, William Murphy, John Smith 1).
* ss_name -- String, this is the player's name as it appears in the spreadsheet (or empty string if there is no history).

Refer to [Issue #15](../../issues/15).