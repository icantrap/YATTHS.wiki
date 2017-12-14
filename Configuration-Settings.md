After starting the script, you have some configuration settings at your disposal.

### Game Version: INTL / JP
Changes the tool between using INTL and JP images for image checking, letting the tool run with the JP
version of the game. However, the JP images are not finished and the following images need to be
captured for the JP version: Give_Heart.png, Info_Received.png, Rec_Gift.png, received_individual.png

### Scroll Speed: Distance in Pixels
The changes the speed when the tool scrolls up through the friend list to find the top of the list. This
does not change the speed in which it scrolls down, which needs to be an exact amount to avoid
skipping users when sending hearts.

### Verbose Logging
This enables verbose logging, which logs considerably more interactions, but logs information which
isn’t required for normal use of the program. Generally, this is used to find out where the program is
failing, and what it is doing when it is failing. Turn this on if the program repeatedly gets stuck
somewhere, to see what it’s stuck doing.

## Heart Claiming
### Claim Individually
Changes the heart claiming from “Claim All” to claiming each heart individually. This only claims hearts,
it does not claim skill tickets. However, it cannot differentiate between being sent hearts and someone
requesting hearts. Because of this, it can either decline or send these hearts. This option is covered later.

### Skip beginning claim
Skips the beginning claim portion of the round, going directly to sending hearts.

### Skip final claim
Skips the final claim portion of the round, going directly to the next round.

## Heart Sending
### Ignore 0 Score Players
Attempts to ignore players who have 0 score. This will often still send to a couple users with 0 scores,
caused by the way in which it detects whether or not there are users with scores on the screen.

### Send hearts to requests in mailbox
This is used in conjunction with Claim Individually. If this is enabled it will send hearts to users in your
mailbox who have run out and are requesting more. If disabled, this will decline sending hearts to those
users.

## Timings
### Minutes Between Rounds: Number of minutes
This changes the delay between when a round ends, and the next round begins.

### Time to Click - Submit: Delay in Milliseconds
This option is a delay between when the tool finds an image and when it clicks after it finds it. This is
useful when animations run longer on your system and you need further delay for the animation to
finish, so the tool doesn’t try to click too early. This runs on any popup that it has to click “OK” to submit
an action.

### Time to Click - Confirmation: Delay in Milliseconds
This does exactly the same thing as the above option, but only does it on popups that confirm an action
was successful, like telling you that your heart was sent successfully.

### Scroll Delay: Delay in Milliseconds
When the tool scrolls to the top, this is the delay between a single scroll and the tool checking for the
first-place user on your friend list. This should be increased if you increase the drag speed, to
compensate for the bouncy animation when you drag near the top of the friends list.