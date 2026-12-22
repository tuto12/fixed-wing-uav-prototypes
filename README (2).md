# Fixed-wing RC airplanes

Four RC airplanes I designed and built in Armenia between 2023 and 2025, from foam, plastic and whatever I could find. None of them flew for more than a few seconds. Each one failed for a different reason, and that is what this repository is about.

![First flight of prototype 0, slowed down](drone-0-first-delta-wing/images/first-flight.gif)

*First flight of prototype 0, slowed down.*

## The airplanes

| | Airplane | What happened | Why |
|---|---|---|---|
| 0 | [Small delta wing](drone-0-first-delta-wing/description.md) | climbed to 10-15 m, stalled | center of gravity too far back |
| 1 | [1.8 m foam airplane](drone-1-large-fixed-wing/description.md) | rolled right after takeoff, crashed | loose nose wheel, maybe not only that |
| 2 | [1.8 m ABS plastic airplane](drone-2-reinforced-uav-platform/description.md) | never took off | far too heavy for the motor |
| 3 | [Delta wing with a ducted fan](drone-3-delta-wing-UAV/description.md) | nose dropped in hand launches | center of gravity too far forward, too little speed |

<table>
<tr>
<td width="50%"><img src="drone-0-first-delta-wing/images/before-paint.jpg" alt="Prototype 0"><br><b>0.</b> My first airplane.</td>
<td width="50%"><img src="drone-1-large-fixed-wing/images/airframe-before-paint.jpg" alt="Prototype 1"><br><b>1.</b> The 1.8 m foam airplane before paint.</td>
</tr>
<tr>
<td width="50%"><img src="drone-2-reinforced-uav-platform/images/airframe-labeled.jpg" alt="Prototype 2"><br><b>2.</b> The plastic one, with the metal profile inside.</td>
<td width="50%"><img src="drone-3-delta-wing-UAV/images/layout.jpg" alt="Prototype 3"><br><b>3.</b> The ducted fan delta on the workbench.</td>
</tr>
</table>

## How one led to the next

The first delta wing was tail-heavy. I blamed the shape and built a long straight wing with a tail instead.

That one was 1.8 m wide and made of foam. The foam was too soft to hold the nose wheel, so I built the same size again from ABS plastic and metal. It was stiff, about 5-6 kg heavier, and stayed on the ground.

![The plastic airplane in the workshop](drone-2-reinforced-uav-platform/images/side-view.png)

*Prototype 2 during assembly.*

After that I went back to a small delta wing, this time with a ducted fan. I moved the battery into a longer nose to fix the balance and went too far.

## Building

Everything was cut, glued and sanded by hand.

![Sanding the wing of prototype 3](drone-3-delta-wing-UAV/images/sanding.gif)

*Sanding the wing of prototype 3.*

Some parts came from whatever was around. The air intake of prototype 3 is a Georgian energy drink can.

![Fan mount of prototype 3](drone-3-delta-wing-UAV/images/fan-mount.jpg)

The transmitter is a FlySky FS-i6X.

## What I would do differently

I built all of them without calculating much first. The estimates in the descriptions I did later, and most of these failures show up in a few lines of math.

For the next one I would start with the numbers: a weight limit, the takeoff speed, the thrust measured on a scale and the center of gravity. Then I would build.

Weights and some dimensions are estimates, marked with "~".
