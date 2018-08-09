The divisor control section allows you to decide how you want to divide each cycle. 

When "Include divisor at the end of last cycle" is checked, the last cycle of your effect will include an extra call to the SV function with fraction 1. It's useful to restore the song's 1x and such. 

See below for more details.

Fixed
=====
Fixed mode divisor will divide your cycle by the count you give. If you set it to 2, you'll have a divisor at 0 and 0.5.
If you set it to 3, you'll have a divisor at 0, 1/3 and 2/3. Set it to 4 and you'll have it at 0, 1/4, 2/4 and 3/4, and so on. If your cycle durations are distinct, every cycle of divisors will have a different length.

BPM
=====
If you want a fixed timespan instead of the varying timespan of Fixed mode, but can't be bothered to calculate it, here you can use a bpm and a beat divisor for calculating the span. A beat divisor will divide a single beat by the amount you set. If you set your BPM to 120, and your divisor to 2, you'll have a divisor every 250ms.

Span
=====
If you already know how long you want your timespan to last in milliseconds, use this mode.