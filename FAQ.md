# Why I see “..” or “*” when messaging a contact

`..` = outgoing message is not ACKed yet (pending/unconfirmed).

`*` = outgoing message is ACKed (delivery confirmed by recipient ACK).
So it’s basically delivery status feedback.

# What the Ping/Pong bot does

The Ping/Pong bot listens for the word “ping” in DMs and replies with “pong”.
In channels it only replies when @mentioned (e.g. @YourNickname ping).
It also has a rate limit, so it won’t answer every time if you spam it. 
If you sent “ping” in a channel without mentioning your @YourNickname, it will ignore it.


# Shutdown voltage is not used for battery %.

Right now:

Battery % uses a fixed range: 3000 mV = 0%, 4200 mV = 100%.
System -> Battery -> Shutdown only sets the auto power-off threshold (e.g. 3500 mV).
So if you set shutdown to 3500 mV, device may shut down around that level, but UI % is still calculated from 3000–4200.

# How to configure Contacts in mobile app

In the mobile app, open Contacts settings and check `Auto add all`.
Then also select which contact types are allowed: `users`, `repeaters`, `rooms`, `sensors`.

Important: `Auto add all` alone is not enough. The type filters must be enabled too.
If you want to add everything automatically, enable `Auto add all` + all type options.

<img src="https://github.com/user-attachments/assets/e30fe71f-ccf4-4f1f-a38a-1b3c3cc85d7a" width="400" alt="IMG_7453" />

# Screen lock and DFU

DFU/bootloader access is separate from UI lock.
`Screen lock` protects the firmware UI, but it does not block hardware reset/bootloader entry.



# How time sync works: APP vs GPS

There is currently no user setting that selects a permanent time source like `APP` or `GPS`.

What actually happens:

`APP` time means the RTC was set from the app / mesh side, for example by `Set device time` from the companion app or by mesh data that advances the local clock.

`GPS` time means the GPS is currently enabled and has a valid fix, so the Time screen labels it as `GPS`.

Important: the `APP/GPS` text in the Time screen is only a status hint, not a source selector.
If GPS is ON and valid, the UI shows `GPS`.
If GPS is OFF or does not currently have a valid fix, the UI shows `APP`.



# Why missed messages do not fully sync to the mobile app after reconnect

The companion firmware focuses on lightweight message delivery and reconnect replay within its current constraints, rather than full history sync.