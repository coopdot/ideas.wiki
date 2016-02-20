# Time
We define time in basically three levels:

* Years - one earth lap around the sun
* Days - one full circle turn around the earth axis
* Seconds - [not as easy](https://en.wikipedia.org/wiki/Second#Based_on_caesium_microwave_atomic_clock), but it's the base unit of time in the International System of Units (SI)

## Years and days
Years are 365.2425 days, according to [the Gregorian calendar](https://en.wikipedia.org/wiki/Gregorian_calendar). Most of the years have 365 days and we add a leap day every 4 years to compensate, except for 3 times every 400 years where we skip a leap day. (Leap seconds ignored.)

It makes sense to use years as it captures a full seasonal cycle. The same is true for days since it matches our day-night cycle where we sleep at night and do everything else during the day.

We have 12 months in a year with 30 or 31 days per month, except February which have 28 or 29 days depending on if we add a leap day or not. We also have 7 day week which doesn't align with the year.

## Days and seconds
Days are divided into 24 hours, hours are divided into 60 minutes and minutes are divided into 60 seconds. So, a day is 24*60*60 = 86400 seconds. (Again, leap seconds ignored.)

Seconds are then expressed in milliseconds (ms), microseconds (&micro;s), nanoseconds (ns) and so on. One could also express the days in 86,4 kiloseconds (ks) where 1ks = 16+2/3 = 16.666... minutes, but I think I have a better idea and I'm not first to have it.

## Centidays
Since 86400 seconds easily divides into 864 seconds in 0.01 days, let's explore this. 

The obvious symbol would be cd, but that is already used for [candela](https://en.wikipedia.org/wiki/Candela) (the SI base unit of luminous intensity). My proposal is to use the Greek letter &tau; (tau) for days (full circle turn) and c&tau; for centidays, with the option of using % (percentage) for legacy character encodings (Mid-day = 50 c&tau; = 50% of a day) or the word "chtau" as in c + &tau;.
