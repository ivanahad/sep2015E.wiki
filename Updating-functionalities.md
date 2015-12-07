## Create a new staff user

To create a new user, you must be logged in as an admin user. You don't need to edit the software source files.

Go to the [following page](http://sep2015e.herokuapp.com/admin/auth/user/add/) and fill the information fields. Click the "Save" button, and you will be redirected to a page where you can enter additional information. **The most important one** is to check the "Staff status" box.

Afterwards, you must go to [this page](http://sep2015e.herokuapp.com/admin/staff/staff/add/) and fill some additional informations on the staff member.

## Change the season

A season is what separate tournaments and user registrations from one year to the other. Changing the current season means hiding the stale information and basically restarting with clean data. Permanent informations such as courts and players are kept, while all links to temporary informations such as tournaments and matches are removed (the information is kept, but hidden).

To change the current season, you must edit the file `sep2015e/current_season`. The new season can be any string (a year is fine).

## Add new registration option

_While we do not ignore that this functionality is very useful, it is also very complicated and error-prone to create an automatized method for it, which is why this detailed guide has been given instead._

To add new registration options (such as wether the players will participate in a barbecue...), you can update the file `players/models.py`. In the class `UserRegistration`, add the following line (replacing the option name by whatever suits you):

    <option name> = models.BooleanField(default=False)

Once that is done, you must change in the file `players/forms.py`, under the class `Meta` located in the class `RegistrationForm`, you will see a variable named `fields`. You must add in that field the name of your new option (`<option name>`).

You must then make the information available for the registering player. To do so, go to `templates/players/register.html` and find the **two** locations of the following code (with `reg1` replaced by `reg2`):

	<div class="row field">
		<div class="col-sm-4">
			<label for="id_bbq">BBQ:</label>
		</div>
		<div class="col-sm-4">
			{{ reg1.bbq }}
		</div>
		<div class="col-sm-4 required">
			{{ reg1.bbq.errors }}
		</div>
	</div>

Make a copy right after it, replace `bbq` by `<option name>` and the label by your user-friendly label for this option.

In order to make this change visible to the staff, you must repeat the last step in the file `templates/staff/particular_player.html`.

Finally, update your models by entering the following commands:

    python3 manage.py makemigrations players
    python3 manage.py migrate