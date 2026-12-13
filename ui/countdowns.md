# Countdowns

Show [countdowns](../client.md#10-countdowns) alongside voice state and mute.
Use tabular digits. Announce each onset once.

| State | Presentation |
| --- | --- |
| Counting | Remaining time and optional label. Update in place on a new deadline. |
| Ringing | Persistent alert with each label and elapsed time. Keep **Stop alarm** or **Stop all alarms** in reach. |
| Snoozed or ended | Return snoozed items to counting. Remove ended items. Close the alert when the last alarm stops. |

Test two overlapping alarms and a later third while offline. Expect [one sound](../client.md#several-at-once).
Stop both ringing alarms by button or tap. Reconnect and verify only the third
remains scheduled. Repeat with the server cancelling one alarm. The other keeps ringing.
