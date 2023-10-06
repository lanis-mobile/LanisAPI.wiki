# Documentation

## LanisClient

### Parameters:

`schoolid`

The id of the school. You can see it in the url at `i=`.

`username`

The username in `firstname.lastname`.

`password`
The password.

### Functions

**`authenticate()`**

*This function must be executed once to use other functions.*

Logs into the school portal and sets the session id in the `auth_cookies`.

***

**`logout()`**

*`url` https://start.schulportal.hessen.de/index.php?logout=all*

Logs out.

***

**`get_substitution_plan()`**

*`url` https://start.schulportal.hessen.de/vertretungsplan.php*

*`post` "ganzerPlan": "true" and "tag": today's date in %d.%m.%Y format*

*`Returns SubstitutionPlan`*

Returns the *whole* substitution plan of the current day.

***

**`get_calendar(start, end, json = True)`**

*`url` https://start.schulportal.hessen.de/kalender.php*

*`post` "f": "getEvents", "start": start and "end": end*

*`Returns Calendar`*

##### Parameters

`start`

Start date in `datetime`

`end`

End date in `datetime`

`json` default is True

Returns `Json` with every property instead of the limited `CalendarData`.

Returns the calendar events between the start and end date.

***

**`get_calendar_of_month()`**

*`Returns Calendar`*

Uses the get_calendar() function but only returns all events of the current month.

***

**`get_tasks()`**

*`url` https://start.schulportal.hessen.de/meinunterricht.php*

*`Returns list of TaskData`*

Returns all tasks from the "Mein Unterricht" page also with the download link of all files in .zip format.