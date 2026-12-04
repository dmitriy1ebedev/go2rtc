# WebOS PiP review branch

- [ ] G8-04: Scope sound monitoring to actual PiP demand. A request starts
  at most one worker; when demand stops the worker and its child exit.
  The Linux regression uses a local stand-in for FFmpeg.
- Physical acceptance remains pending: close PiP or switch off the TV,
  then verify no fork FFmpeg processes remain after 30 seconds. This is
  a candidate branch, not an installed release.
