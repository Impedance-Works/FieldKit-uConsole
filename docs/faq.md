# Questions

**Will this get my product certified?**
No. You still need a test lab for that. Fieldkit helps you arrive with fewer surprises.

**If my scan is clean, will I pass?**
Not for certain. A bench is not a test chamber, and a scan covers emissions only.

**Is it useful without a calibration?**
Yes. You can find which frequencies stand out, match them to clocks, find them on the board, and see if a fix helped. You will not get a pass or fail.

**Can I test conducted emissions with the uConsole alone?**
No. You need a LISN, and a receiver that reaches down to 150 kHz. The RTL-SDR stops at about 24 MHz.

**Why do I see peaks when my product is off?**
Those are radio stations, phones and other electronics nearby. Use [EUT on/off](first-scan.md#scan-the-empty-room-first) to separate them.

**Is the quasi-peak level real?**
It is an estimate. During a sweep it comes from max hold and average. The final measurement is closer, because it models the CISPR 16-1-1 detector, but the radio is still not a CISPR receiver.

**Does it need the internet?**
Scanning, results and saved reports work without it.

**Do you make the uConsole?**
No. ClockworkPi does. Fieldkit is software that runs on it.

**When can I download it?**
We have no date yet. Choose **Watch > Custom > Releases** on this repository to hear about it.

**Is the source code here?**
No. This repository has the guides, examples and issue forms.

Something missing? [Ask us](../../../issues/new/choose).
