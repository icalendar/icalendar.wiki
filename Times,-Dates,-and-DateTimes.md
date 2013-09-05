It is important to use the correct class for your dates and times to get the output you desire:

* For a date and time use `.to_datetime` on your Time object or use a DateTime object to begin with.
* If you just want a time use a Time object or call `.to_time` to coerce your object into a Time.
* Use a Date object if you just want a date outputted.