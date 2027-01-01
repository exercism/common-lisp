# Hints

## 1. Compute the Gigasecond anniversary date

- A Universal time is a number of seconds since the epoch.
- Common Lisp has a pair of functions which can encode or decode a 
universal time
- Multiple values from a function can be captured into a list with the use of the right macro.
- While the time-zone parameters of [`decode-universal-time`][hyperspec-decode-universal-time] and [`encode-universal-time`][hyperspec-encode-universal-time] are optional, they are important. What are their default values?
- A solution that relies on the default time zone may pass on one computer and fail on another, especially if daylight saving time starts or ends between the two dates.

[hyperspec-decode-universal-time]: http://www.lispworks.com/documentation/HyperSpec/Body/f_dec_un.htm#decode-universal-time
[hyperspec-encode-universal-time]: http://www.lispworks.com/documentation/HyperSpec/Body/f_encode.htm#encode-universal-time
