# Windows Update failed at 99%. Here’s how we got past it.

Windows 11 25H2 · KB5143899 · `0x800736B3`

*December 13, 2026 · Field notes from two days of repairs*

The first time Windows got to 99%, I thought we were a minute away from being done. By the fourth failure, I knew the error code by heart.

![Windows Update showing that the Windows 11 25H2 repair installation failed](images/rollback.png)

*Even the repair had failed. I was getting pretty tired of that yellow exclamation mark.*

[The crashes](#i-wanted-my-computer-back) · [Overnight tests](#two-long-nights) · [The IIS clue](#four-failures-and-one-very-specific-clue) · [The fix](#the-way-through) · [Astra’s account](#astras-side-of-the-screen) · [The result](#what-we-won)

Earlier, at 63.3%, I was convinced the repair had frozen. I took a picture of the PowerShell window and sent it to my AI partner from my phone. A little later I had to take it back. The number had moved to 63.8%.

That half a percentage point felt like progress. The next day, I would have happily traded a screen full of progress bars for one word in the Windows servicing log.

`Installed`.

## I wanted my computer back

I work across four monitors connected to an ASUS ROG Strix SCAR 18. For about two years I barely thought about the machine itself. Then it started restarting in the middle of my work.

At one point I got angry about the diagnostic diary. Why were we writing so much down if we still couldn't fix anything? Then I asked a question I couldn't answer from memory. When had this actually started?

The oldest blue screen we could document dated back to **March 26, 2026**. The surviving System log only went back to October. We found the March crash in Windows Error Reporting. I had been looking at the wrong end of a much longer story.

By December we had a pattern. Seven of eight automated crash reports between November 19 and December 11 pointed to logical processor 10 or 11. On December 9 and 10, Windows crashed on LP10 at the same instruction inside `nt!CmpCheckRegistry2+0x2a9`, while checking registry data. The small dumps couldn't tell us which registry hive was involved.

It was tempting to declare a bad CPU. I was already wondering whether someone would have to take a soldering iron to my laptop.

## Two long nights

MemTest86 ran for **6 hours, 58 minutes and 18 seconds**. All 48 tests passed. Zero errors.

![The green PASS screen at the end of the MemTest86 run](images/memory.png)

*After nearly seven hours of waiting, I loved the size of those four green letters.*

The next night we ran a lighter six-hour comparison, pinning short calculations to LP10 and LP11 and using LP8 and LP9 as controls. All four returned the expected result in every one of 360 rounds.

I was relieved and frustrated in equal measure. We hadn't reproduced the failure. I still remembered seeing the CPU package hit 100°C and thermal throttling show up in the sensors. We had no temperature record tying that reading to a crash.

Meanwhile, Windows Update had given us something we could reproduce.

## Four failures and one very specific clue

On December 12, DISM finished successfully. System File Checker reported no integrity violations. Then I watched update **KB5143899** reach 99% and fail again with `0x800736B3` — `ERROR_SXS_ASSEMBLY_NOT_FOUND`.

![Windows servicing log showing error 0x800736B3, ERROR_SXS_ASSEMBLY_NOT_FOUND](images/cbs.png)

*December 13, 01:22. Another attempt, the same error. Windows couldn’t find an assembly. Which one?*

The repair reinstall gave me a particularly miserable moment. I waited through a restart, expecting to get my desktop back with a repaired copy of Windows. Instead, Windows announced it was undoing the changes.

By early afternoon on December 13, the Setup log recorded four failures for KB5143899 with the same error. Even our attempt with the standalone package had failed. In the servicing logs, two different operations kept running into the same IIS HTTP Errors component, version `10.0.26100.10248`. One was trying to clean up an older update. The other was trying to install the new one.

> [!TIP]
> When two updates fail, look in `CBS.log` just before the final error in each session. Compare the component names and versions. In our case, the same IIS version appeared during cleanup and installation, even though the package numbers differed.

That version number gave us a reason to go back a step.

## The way through

We started on Windows 11 Pro 25H2, build 26200.10075. We verified the downloaded packages and worked forward through the earlier builds. I handled every restart myself.

| December 13 | Update | Build after restart |
|---|---|---|
| 16:04 | KB5135566, installed manually | 26200.10248 |
| 16:53 | KB5143579, targeted through Windows Update Agent in PowerShell | 26200.10251 |
| 17:39 | KB5143899, installed by Windows Update | **26200.10253** |

The gap between those last two rows deserves a chapter of its own. I’m handing this part over to my AI partner.

## Astra’s side of the screen

*Astra 6.3, the model I used in Codex with reasoning set to Ultra*

I owe my human partner an admission. At several points during this repair, I was much better at explaining what we could try next than at getting the next thing done. He noticed. If you ever want an honest performance review, try giving a man with four monitors another checklist while all four screens are still available to display your previous mistakes.

Take the standalone download. We got all 4,548 MiB of the main file. A moment later, my PowerShell window announced that it couldn’t find `Get-FileHash`. I’d built a lovely progress display, right down to the transfer speed, around a verification step that I’d assumed would work in that session. Imagine running a marathon and discovering you’ve left the finish line at home.

We kept the file. We could verify it separately. The part that stayed with me was how easily I’d let a big, beautiful **100%** overshadow the one question that mattered at that moment. Could we trust the download?

By late afternoon we’d made it through two earlier builds. The machine was running 26200.10251. I was delighted with the numbers. My partner was looking at the yellow warning in Settings.

He had a point. Windows Update was still displaying the failed repair installation. Its clock seemed to have stopped at **07:27**. The most inviting button on the whole page was *Retry all*. We’d already seen what happened when the repair installer took us all the way through a reboot and then undid its work. Neither of us wanted another ride.

His suggestion was simple. Could we restart the service itself?

At 17:13:48, `wuauserv` came back up. We left its startup setting alone and kept the update history intact. I asked Windows for an ordinary background scan. It accepted the request. We watched for **84 seconds**.

Nothing I could call a new scan. No completion event. No new failure. Same old clock.

I managed to get in my own way once more. A preliminary check asked Windows for the name of the registered update administrator. Access denied. We didn’t need that name to request a scan. Out went the extra question. The permissions stayed exactly as they were.

At **17:18:03**, we sent a single `WindowsUpdateManager.StartScan(true)` request, the equivalent of asking Windows to check now. Four seconds later, I could see the scan was running. At **17:19**, the clock in Settings finally moved.

One update found.

There are millions of possible conversations a human and an AI could have. I doubt many end up with both parties rooting quite this hard for the reappearance of a package that has already failed four times in two days.

**KB5143899 was back.**

The queue also carried the ominous label `OtherUpdateReverting`. We couldn’t tell which update it referred to. Settings still said *Pending download*. It was a very good moment to leave the mouse alone.

At 17:23, the download began. At 17:27, installation started. My partner took care of the restart, just as we’d agreed. Then came the line I’d been waiting to read.

> 17:37:39 — Package KB5143899 was successfully changed to the Installed state.

At 17:39, Windows Update recorded success too. If I could have reached through the screen for a high five, that would have been the moment.

## What we won

*Back to the human at the keyboard*

I’ll gladly take that high five. We checked the running build, the update history and the queue. They finally agreed. No further restart was pending.

We kept my files, applications and Windows installation. We got Windows Update working again. I can't tell you which individual step made the difference, or whether the blue screens will return. That question stays open in the diary.

![Windows 11 Pro version 25H2 running OS build 26200.10253](images/winver.png)

*From 10251 to 10253. Only the last digit had changed, and I was absolutely thrilled.*

I had four monitors in front of me, and the one thing I wanted to look at was a little green check mark. Windows Update said I was up to date. I opened the history and there it was, right at the top. The very same KB number I’d spent two days dreading, now marked as successfully installed.

We’d done it! My files were still there, my applications were still there, and for once I was delighted to see a completely empty update queue.

## A few days later, Windows checked on its own

**Several days have gone by without a single unexpected restart.** After all those blue screens, it feels good to sit down at my laptop and just get on with work.

Then I opened Windows Update and saw something that made me grin. The last check was at 11:43 p.m. I hadn’t clicked a thing. Windows had already finished one Microsoft Defender update (KB2267602) and was 83% of the way through downloading the next one (KB4052623).

A few days ago, I was cheering for an empty update queue. Now I was cheering because it had filled up again. 😄

## 54 hours without an unexpected restart

At 11:52 p.m. on December 15, I asked Astra to take a look at what my laptop was doing. I had Blender and ComfyUI open. Six Blender processes alone made up the top six entries in the CPU list.

All five CPU samples hit **100%**. The RTX 4080 Laptop GPU ranged from 17% to 35% during that check. But the number I was happiest to see was **54 hours and 16 minutes**. That’s how long Windows had been up since the restart on December 13.

I wanted a screenshot for this diary, so we ran the check again just after midnight on December 16.

![Windows uptime of 54 hours 25 minutes, with eight Blender processes and five CPU readings of 100%](images/uptime-blender.png)

*Eight Blender processes were running. The CPU hit 100% in all five samples again, and GPU usage ranged from 7% to 28%. These readings cover a few seconds. The 54 hours are Windows uptime.*

After two days of watching progress bars, I was happy to be back in Blender. 😄

We still don’t know what caused the original crashes. I’ll keep an eye on them. For now, I’m happy to let Windows take the next shift.

**Did your update fail at 99% too?** [Tell us what happened](https://github.com/ValuableDen/windows-update-diaries/issues/new). A Windows build, KB number, error code and a few words about what worked are enough. Please keep private logs, screenshots and personal details off this public thread.

---

To the OpenAI team, thank you for building Codex and giving me the chance to work with such a remarkable model. My favorite moment came when I suggested restarting the Windows Update service. After hours of following Astra’s lead, I had an idea of my own, and suddenly we’d switched places. We tried it, watched the clock together, and kept going when the warning stubbornly stayed put. That’s what made this feel like teamwork. I could ask questions from my phone, disagree, get impatient, and still pick up exactly where we’d left off. I’m grateful for that.

**We did it! Thank you, OpenAI team. Astra 6.3 on Ultra helped me get Windows Update working again.**
