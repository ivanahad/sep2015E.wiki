## Change the season

A season is what separate tournaments and user registrations from one year to the other. Changing the current season means hiding the stale information and basically restarting with clean data. Permanent informations such as courts and players are kept, while all links to temporary informations such as tournaments and matches are removed (the information is kept, but hidden).

To change the current season, you must edit the file `sep2015e/current_season`. The new season can be any string (a year is fine).

## Add new registration options

To add new registration options (such as wether the players will participate in a barbecue...), you can update the file `players/models.py`. In the class `UserRegistration`, add the following line:

    <option name> = models.BooleanField(default=False)