# What is a "Civil Time"?

Civil time is the legally recognized representation of time for ordinary affairs (cf. http://www.merriam-webster.com/dictionary/civil). It is a human-scale representation of time that consists of the six fields — year, month, day, hour, minute, and second (sometimes shortened to "YMDHMS") — and it follows the rules of the Proleptic Gregorian Calendar, with 24-hour days divided into 60-minute hours and 60-second minutes. Civil times are independent of all time zones and do not suffer from human-imposed complexities such as daylight-saving time (DST).

# What is an "Absolute Time"?

Absolute time uniquely and universally represents a specific instant in time. It has no notion of calendars, or dates, or times of day. Instead, it is a measure of the passage of real time, typically as a simple count of ticks since some epoch. Absolute times are independent of all time zones and do not suffer from human-imposed complexities such as daylight-saving time (DST). Many C++ types exist to represent absolute times, classically `time_t` and more recently `std::chrono::time_point`.

# How do I represent a "date"?

Date's (i.e., a year, month, and day) are the most common representation of civil time. In the CCTZ civil-time library dates are represented by instances of `cctz::civil_day`.

# Does the civil-time library support leap days?

Yes. Leap days are a feature of the Gregorian calendar, which is fully supported by the civil-time library.

# Are leap seconds supported?

Leap seconds are a function of a time zone, not a calendar, so they are not representable in the civil-time domain.

# What about daylight-saving time?

Daylight-saving time (DST) is a complexity of time zones, not the Gregorian calendar, so DST is not part of civil time. The civil-time library exposes a regularized domain where every day has exactly 24 hours. This allows programs to be written in a time-zone agnostic way. DST complexities are only encountered when converting from the civil-time domain to the absolute-time domain (see the `cctz::time_zone::lookup()` function).