Time emission controls how long cycles last, when cycles begin, and the number of cycles. Blackhole offers several models to make this task as painless as possible. Suggestions are always welcome for more time input modes.  

Start time and End time parameters convert osu! timestamps to milliseconds. Start Time always marks where the effect starts. That way, you can reuse other parameters if they're consistent.  

Unless noted, all cycles are _contiguous_ - the end of the section inmediately leads to the start of the next one.

Duration
=====
Duration mode is as straightforward as it gets. Its parameters consist of the starting time of the first cycle, the duration of each cycle, and the number of cycles. 

Start-end pair
=====
Instead of using a fixed span that you'd have to calculate yourself, Blackhole offers the option of grabbing two osu! timestamps and calculating the duration of the cycle based off those timestamps. 

Beats
=====
Beats calculate the span of the cycle by using a bpm and the number of beats at that BPM. You have to manually input how many times the amount of beats repeat - in the form of cycles. In general, `cycles * beats` is the total beats that the total effect lasts, where `beats` is how long a single cycle lasts. 

Note times (Fixed duration)
=====
This mode uses a fixed time span (like duration) but every cycle begins at the distinct times of the pasted note data. Useful if you want to make effects like teleporters that follow notes with rhythms that are not equidistant.

Note times (Varied duration)
=====
Like previous, but the duration of every cycle is given by the time to the next note. 
