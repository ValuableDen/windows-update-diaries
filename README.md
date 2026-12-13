# Windows Update got to 99%. Then we had to start over.

*December 13, 2026 · Two days inside a Windows 11 repair, with a much older mystery still open*

At 63.3%, I was convinced the repair had frozen. I took a picture of the PowerShell window and sent it to my AI partner from my phone. A little later I had to take it back. The number had moved to 63.8%.

That half a percentage point felt like progress. The next day, I would have happily traded a screen full of progress bars for one word in the Windows servicing log.

`Installed`.

## I wanted my computer back

I work across four monitors connected to an ASUS ROG Strix SCAR 18. For about two years I barely thought about the machine itself. Then it started restarting in the middle of my work.

At one point I got angry about the diagnostic diary. Why were we writing so much down if we still couldn't fix anything? Then I asked a question I couldn't answer from memory. When had this actually started?

The oldest blue screen we could document dated back to **March 26, 2026**. The surviving System log only went back to October. We found the March crash in Windows Error Reporting. I had been looking at the wrong end of a much longer story.

By December we had a pattern. Seven of eight automated crash reports between November 19 and December 11 pointed to logical processor 10 or 11. On December 9 and 10, Windows crashed on LP10 at the same instruction inside `nt!CmpCheckRegistry2+0x2a9`, while checking registry data. The small dumps couldn't tell us which registry hive was involved.

It was tempting to declare a bad CPU. I was already wondering whether someone would have to take a soldering iron to my laptop.

## Two long nights

MemTest86 ran for **6 hours, 58 minutes and 18 seconds**. All 48 tests passed. Zero errors. The next night we ran a lighter six-hour comparison, pinning short calculations to LP10 and LP11 and using LP8 and LP9 as controls. All four returned the expected result in every one of 360 rounds.

I was relieved and frustrated in equal measure. We hadn't reproduced the failure. I still remembered seeing the CPU package hit 100°C and thermal throttling show up in the sensors. We had no temperature record tying that reading to a crash.

Meanwhile, Windows Update had given us something we could reproduce.

## Four failures and one very specific clue

On December 12, DISM finished successfully. System File Checker reported no integrity violations. Then I watched update **KB5143899** reach 99% and fail again with `0x800736B3` — `ERROR_SXS_ASSEMBLY_NOT_FOUND`.

The repair reinstall gave me a particularly miserable moment. I waited through a restart, expecting to get my desktop back with a repaired copy of Windows. Instead, Windows announced it was undoing the changes.

By early afternoon on December 13, the Setup log recorded four failures for KB5143899 with the same error. Even our attempt with the standalone package had failed. In the servicing logs, two different operations kept running into the same IIS HTTP Errors component, version `10.0.26100.10248`. One was trying to clean up an older update. The other was trying to install the new one.

That version number gave us a reason to go back a step.

## The way through

We started on Windows 11 Pro 25H2, build 26200.10075. We verified the downloaded packages and worked forward through the earlier builds. I handled every restart myself.

| December 13 | Update | Build after restart |
|---|---|---|
| 16:04 | KB5135566, installed manually | 26200.10248 |
| 16:53 | KB5143579, installed manually | 26200.10251 |
| 17:39 | KB5143899, installed by Windows Update | 26200.10253 |

Between those last two rows came the part that nearly fooled me. The build had changed, yet Settings still showed the failed repair and a last check at **07:27**.

We restarted the Windows Update service. The old warning stayed put. We then requested a fresh user-initiated scan. At **17:19** the list changed. The failed repair disappeared and Windows offered exactly one update. I knew that KB number by heart.

At 17:23 the download began. At 17:27 installation started. After my restart, the servicing log recorded `Installed` at 17:37:39. Windows Update confirmed success at 17:39.

This time we checked everything I had learned to distrust in isolation. The running build matched. Update History showed success. The queue was empty. No further restart was pending.

## What we won

We kept my files, applications and Windows installation. We got Windows Update working again. I can't tell you which individual step made the difference, or whether the blue screens will return. That question stays open in the diary.

For once, I was very happy to see a completely empty list.

**Astra 6.3 on Ultra won.**
