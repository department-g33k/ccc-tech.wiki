## Facebook Streaming Troubleshooting

These are some of the most common problems we experience with Facebook Live Streaming, along with steps to fix them.

###### OBS Error Message: "Could not access the specified channel or stream key, please double-check your stream key.  If it is correct, there may be a problem connecting to the server."

There are two things that cause this:
 - the __Stream Key__ provided by Facebook must be copied exactly into OBS.  The Stream key is essentially a password, so if it doesn't match, the stream won't start.
 - Prior to Sunday, November 10, we also had to supply a "Streaming URL" from Facebook to OBS.  Facebook periodically changes this URL, so often this error was the result of Facebook changing the URL, and our needing to update it in OBS.   __However__,  with the OBS update on November 10, OBS needs only to be told we're streaming to Facebook, and it "knows" the right URL.

Steps for troubleshooting these errors:
1.  Verify the Stream Key from Facebook matches OBS
2.  Check for an Update to OBS
