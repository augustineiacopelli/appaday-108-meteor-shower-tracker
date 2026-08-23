# AppADay 108: Meteor Shower Tracker

An honest meteor shower planner. Twelve major annual showers, a countdown to
the next peak, and an hourly rate that is actually corrected for your
latitude, your Bortle class, and tonight's moon, rather than just the
published ZHR everyone quotes and nobody adjusts.

Live: https://augustineiacopelli.github.io/appaday-108-meteor-shower-tracker/

## What it does

**Tonight** shows the expected rate right now, worked out from radiant
altitude, sky brightness at your Bortle class, and moon interference, plus a
plot of the radiant and moon climbing through the night against the
astronomically dark hours.

**Session** runs a Poisson calculation against a minutes slider, so instead
of a single number you get real odds: how likely you are to see at least 1,
5, 10, or 25 meteors in the time you're willing to spend outside.

**Nights** scores the eleven nights around peak and flags the actual best
one, since the night of maximum is not always the night with the darkest
sky. It says so plainly when peak night wins outright, and explains why when
it doesn't.

**Year** is a full annual reference list, moon condition at peak included,
tap any shower to load it above.

## Under the hood

Radiant and moon altitude come from Greenwich and local sidereal time and
standard spherical astronomy. Moon position and phase use Paul Schlyter's
low precision formulas, good to a few arc minutes. The rate itself is the
IMO's zenithal hourly rate correction: ZHR times sine of radiant altitude,
divided by the population index raised to (6.5 minus limiting magnitude).
Sky brightness starts from your Bortle class and is degraded by moonlight
and by twilight, so the rate correctly drops to zero before dark and stays
there.

Every number on the page is a model estimate off real geometry, not a
promise. The app says so.

## Build

Single `index.html`, vanilla HTML, CSS, and JavaScript. No frameworks, no
build step, no API calls. Google Fonts is the only external resource.
Latitude, longitude, and Bortle class are stored in `localStorage`, wrapped
in try/catch. Dark, high-contrast, red-or-amber night-vision styling,
mobile-first from 375px.

Category: Utility (U). App 108 of [AppADay](https://augustineiacopelli.github.io/appaday/).
