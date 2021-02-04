# Crowdsourced Performance Booking App 

A new user by default has a patron account. User can set up multiple artist and/or venue accounts, but can only ever have one patron account. 

Any account_type (artist, venue or patron) can initiate a performance. If the initiating account is an artist or venue, the performance's status is set to "proposed" by default. If the initiating account is a patron, the performance's status is set to "requested" by default. 

Artist-initiated performances must have at least one requested venue and at least one requested date, and can have additional requested artists -- these account_ids are added to the "req_accounts" array, and dates to the "req_dates" array. The initiating artist’s account_id is automatically added to the "conf_artists" array. 

Venue-initiated performances must have at least one requested artist and at least one requested date -- these account_ids are added to the "req_accounts" array, and dates to the "req_dates" array. The initiating venue’s account_id is automatically set as the "conf_venue". 

Patron-initiated performances must have at least one requested artist and at least one requested venue -- these account_ids are added to the "req_accounts" array. The initiating patron’s account_id is automatically added to the "patrons" array. Patrons can also add themselves to the "patrons" array of any existing performance, provided they are not associated with related artist or venue accounts. However, patrons are not required for a performance to be confirmed. Note: Patron-initiated performances cannot include requested dates, as performance date must be coordinated by confirmed artist(s) and venue. 

Artists and venues in the "req_accounts" array are given the option to confirm (move account_id to conf_artists array or set as conf_venue) or decline (remove account_id from req_accounts). If an artist or venue confirms, the performance’s status transitions to “proposed”.

An initiated performance's status transitions to “confirmed” only when it has ALL of the following: a confirmed venue, at least one confirmed artist, and a confirmed date. (Date confirmation venue/artist workflow TBD).
