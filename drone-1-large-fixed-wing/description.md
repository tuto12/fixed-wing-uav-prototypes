# Prototype 1: 1.8 m foam airplane

My first large build. It took about a month and a half. It got off the ground once and crashed right after takeoff.

![Top view](images/prototype-overview-top.png)

![Airframe before paint](images/airframe-before-paint.jpg)

*Glued XPS airframe before painting, September 2023.*

| | |
|---|---|
| Wingspan | ~1.8 m |
| Weight | ~7 kg (estimate) |
| Airframe | XPS foam on a ~1.5 mm ABS sheet |
| Motor | brushless, 3600 KV, propeller |
| ESC | 80 A |
| Battery | 3S LiPo (11.1 V) |
| Radio | FlySky, 6 channels |
| Video | 5.8 GHz FPV camera, goggles and laptop |

Ailerons and elevator are moved by servos. The landing gear is electric and retractable, and the nose wheel is steered from the transmitter.

## What went wrong

The plane was very hard to steer on the ground. The nose wheel was loosely connected to its servo and to the body, so bumps on the runway turned it by themselves. On a good run it went more or less straight:

![Ground run](images/ground-run.gif)

And on a bad one it turned sideways ([full video](images/ground-run-test.mp4)):

![Plane turning on the runway](images/ground-run-turn.gif)

On the last run it lifted off, rolled to one side straight away, went off course and crashed.

I always blamed the nose wheel, but I am not sure it was the only cause. A roll right after liftoff can also come from taking off too slowly, so that one wing stalls, or from the motor torque. I had no flight data to check this.

## Takeoff speed estimate

I did this later. The wing chord is about 0.2 m (from photos), so the wing area is about 0.36 m². With 7 kg and an assumed maximum lift coefficient of 1.2, the plane needs about 16 m/s (58 km/h) to take off. That is a lot of speed to reach in a straight line with a loose nose wheel.

## What I changed

XPS is soft, so the wheel mount had nothing rigid to hold on to. For the next plane I switched to plastic with metal parts.
