It is important to use the correct type for dates and times. Each date and time type in the iCalendar spec has its own default value, which it will convert all values to unless specified explicitly as an `Icalendar::Value` subclass.

Most parameters default to a `DATETIME` type, and so any normal Ruby Date or DateTime or Time object will be acceptable if you wish the output to be of `DATETIME` type.

All Day Events
==============

Sometimes, that is not what you wanted, such as the case of all-day events. To get an all-day event, the `dtstart` and `dtend` values must be of type `DATE`. You can get this with:

```ruby
event.dtstart = Icalendar::Values::Date.new(Date.new(year, month, day))
```

Similarly, there is a `Icalendar::Values::Time` class if you want just the time and not the date in a property that otherwise would get a full `DATETIME`

To conform with the [iCalendar RFC](https://tools.ietf.org/html/rfc5545) the `dtend` value must be later than the `dtstart` value. In the case of a single all-day event, the `dtend` should be the next day.