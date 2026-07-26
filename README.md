# Mouse Speedometer

*Measure how fast you can wiggle your mouse. Yes, really.*

A silly web app that calculates your mouse speed in multiple units (m/s, cm/s, km/h, mph, and impressively useless km/s) using trigonometry and rolling averages.

## What Does This Do?

You move your mouse around in a box. A gauge appears with a needle that swings left-to-right based on how fast you're moving. The faster you go, the more the needle swings. It's like a real speedometer, but for your mouse pointer.

Perfect for:
- Proving you're the fastest mouse-wiggler in your office
- Waste 10 minutes in a productive way

## How the Math Works

### 1. **Distance Calculation**
Every time your mouse moves, we calculate the Euclidean distance between frames:
```
distance = sqrt(Δx² + Δy²)
```
Classic Pythagorean theorem. Nothing fancy.

### 2. **Speed Conversion**
Pixels per second aren't real-world measurements. So we convert using a calibration ratio (pixels-per-cm):
```
speed (cm/s) = distance (pixels) / pixelsPerCm / time (seconds)
```
The calibration is what you enter or measure with the "Auto Calibrate" button.

### 3. **Smoothing (120ms Rolling Window)**
Raw mouse events are noisy garbage. We keep the last 120ms of speed samples and average them:
```
avg_speed = mean(speeds from last 120ms)
```
This prevents the needle from twitching like a caffeine-addicted insect.

### 4. **Needle Rotation (The Fun Part)**
The needle rotates using parametric circular motion:

```
angle = -90° + (speed / maxSpeed) × 180°
```

This maps speed (0 to max) onto a -90° to +90° angle sweep.

Then we convert to Cartesian coordinates using sin/cos:
```
x = centerX + radius × sin(angle)
y = centerY - radius × cos(angle)
```

The **minus sign on y** is crucial because SVG coordinates increase downward, but we want the needle pointing up when idle and sweeping right as speed increases. Using `cos()` (not `sin()`) + negation inverts the direction perfectly.

### 5. **Arc Animation**
The colored arc fills using SVG `stroke-dashoffset`. The arc is 408 pixels long, and we slide the dash offset based on speed:
```
dashOffset = 408 × (1 - fractionOfMaxSpeed)
```
As speed increases, dashOffset decreases, revealing more of the colored arc. It's like a progress bar made fancy.

## How to Use

1. **Pick a unit** - or waste time trying all five
2. **Calibrate** (optional) - click "Auto Calibrate" and drag a known distance (e.g., 10cm) inside the box
3. **Move your mouse** inside the dashed box
4. Watch the needle go **brrrrr**

The gauge automatically resets to 0 when:
- You stop moving for 250ms
- You move your mouse out of the box
- You change the unit

## Technical Stack

- **HTML5 SVG** - because canvas is overrated
- **Vanilla JavaScript** 
- **CSS** - for making it look less ugly than it could

## The Units

| Unit | Max | Why? |
|------|-----|------|
| m/s | 5 | Realistic mouse speed is ~5 m/s |
| cm/s | 500 | Same thing, bigger numbers |
| km/h | 18 | Because why not |
| mph | 11 | For our American friends |
| km/s | 0.005 | Absolutely useless but technically possible |

## Files

- `index.html` — The whole app (it's all in one file, sorry)
- `styles.css` — Makes it not look terrible
- `README.md` — This file

## Browser Compatibility

Should work in any modern browser. Probably. Maybe test it first.

## Inspiration

> "Let us run with perseverance the race marked out for us." — [Hebrews 12:1-2](https://www.biblegateway.com/passage/?search=Hebrews%2012%3A1-2&version=NIV)


---

I had too much free time.
