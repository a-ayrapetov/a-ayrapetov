# Two links, one in use

An access switch has two uplinks in a port-channel. Everything is up, no errors, no alarms, and every upload still leaves through one link while the other one sits empty.

It is a two-lane road where a sign tells every car to take the left lane. Nothing is broken. The sign is wrong.

## Why it happens

A port-channel does not deal packets out evenly. It runs a few header fields through a hash, and the result picks the link. If the hash looks at the source MAC, and the uplink is routed or carries VXLAN, every frame leaves with the same source MAC: the switch's own. Same input, same link, every time.

Nobody notices, because no single command says "one of these links is idle". Port health is clean, the bundle is up, and the graph for the bundle looks normal.

## Find it

1. Read `show interfaces` for the bundle and its members twice, a minute or more apart.
2. Work out what each member sent from the byte counters. [ifbalance](https://github.com/a-ayrapetov/cisco-interface-health#is-the-port-channel-using-both-links) does this from two text files.
3. Read `show etherchannel load-balance` to see which fields the hash uses.

Look at each direction on its own. The far end decides how downloads are spread, with its own hash.

## Before the change

- The setting is global on the platforms I used it on: it moves every port-channel on that switch. Confirm the uplink is the only one in use, or include the others in the plan.
- Check what your platform and version offer. A hash on source and destination IP plus ports spreads far more than one on MAC addresses.
- One line on a switch that is managed by a controller goes in through the controller, as a template. The preview must be exactly that one line.
- Say plainly what it does not do. One large transfer still uses one link. If the real limit is further along the path, nothing gets faster today; you removed the next limit.

## The change, one switch at a time

1. Checks only, on every switch. Nothing is changed. Every switch has to pass before the first window.
2. Start with one switch and hold it under watch. The busiest ones do not go first.
3. For each switch: backup, confirm identity, both links in the bundle, preview the one line, typed `YES`, deploy.
4. Ping devices behind the switch every second, and read the switch while it settles. The longest loss I have seen in these windows is one second.
5. Roll back without asking if the loss runs long, a link leaves the bundle, or new errors appear.
6. The next switch starts only when the last one is proven good. "Could not read it" is not good.
7. Read the counters again in business hours. That is the proof that counts.

## What the script had to learn

- **Quiet is not a failure.** A switch with almost no traffic at night cannot show a split. The first version called that CHECK and somebody had to be told it was fine. Now it says QUIET, and the check runs again by day.
- **The bundle counter can lag its members.** Over a 20 second sample the bundle and the sum of its members disagreed by more than half, while both reported the same bit rate. Sample for a minute or more, or compare rates.
- **A change nobody watched does not stay in.** Ctrl+C, a crash in the watch and a deploy that lands late all end the same way: the old setting goes back.
- **A config backup is full of secrets.** Password hashes and keys get masked before the run folder leaves the host. The full copy stays where it was taken.
- **Plant faults on purpose.** Break the script in twenty places and see how many the tests catch. The ones they miss are the ones to fix first.

## What will not find it

- Checking cables and optics. The idle link is healthy; nothing is being sent to it.
- The bundle graph. It shows the total, and the total is right.
- Adding a third link. With the same hash it becomes a second idle one.

Related: [Production change by script](gated-production-change.md), [Two sources and a proof](two-sources-and-a-proof.md).
