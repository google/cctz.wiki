# What is a time zone?

Time zones are geo-political regions within which human-defined rules are shared to convert between the absolute-time and civil-time domains. A time zone's rules include things like the region's offset from the UTC time standard, daylight-saving adjustments, and short abbreviation strings. Time zones often have a history of disparate rules that apply only for certain periods, because the rules may change at the whim of a region's local government. For this reason, time-zone rules are usually compiled into data snapshots that are used at runtime to perform conversions between absolute and civil times. Time zones are named using names defined by the [IANA time zone database](https://www.iana.org/time-zones). Examples of time zone names are

* "America/Los_Angeles"
* "Europe/London"
* "Australia/Sydney"
* "Asia/Tokyo"

Note that "PST" and "EDT" are abbreviations, not time zone names.

# How do I get the offset for a time zone?

Well-written code should never care about the UTC offset of a time zone. Time zone offsets can and do change, and they are only valid at particular times. Moreover, there is nothing correct that can be done with a UTC offset other than print it, and for this there is the `cctz::format()` function. So, the answer to the question is that you should never care about the UTC offset.

# Oh, come on. Just tell me how to get the offset, please.

OK, fine. We're aware that there are some old and imprudent APIs that use UTC offsets, and in order to use them, you must provide this offset. In these cases you can get the offset from the `cctz::time_zone::absolute_lookup` struct. But note that the offset is only valid for the specific time point that was used to look it up.

# How do I compute a "local" `std::chrono::time_point`?

There is no such thing as "local" absolute time, so you cannot compute a local `time_point`. However, it is not uncommon to see legacy code that does this in order to make the absolute time in UTC appear to be in some other time zone. This is a misguided strategy called "epoch shifting" that loses information and may not be reversible. For more about epoch shifting, see the [video talk from CppCon 2015](https://www.youtube.com/watch?v=2rnIHsqABfM&feature=youtu.be&t=12m30s).

Thankfully, epoch shifting is never needed with a proper time-zone library such as the one provided with CCTZ. Anywhere you think you need an offset, you really need a `cctz::time_zone`. If you follow the concepts and APIs provided by CCTZ, you'll find that you never need to compute with UTC offsets and your code is much simpler.

Rule of thumb: **never** do arithmetic with a UTC offset.

# What exactly is UTC?

The [Wikipedia article on UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) has lots of great info. Here we'll distill the information down to some important facts. UTC is the international standard for *civil time*. Local times around the world are defined as offsets from UTC. ...