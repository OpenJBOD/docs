# Environment and fans

The **Environment** page controls how Tank cools the enclosure: which temperature
sensor it listens to, how fan speed follows temperature, and how the fan controller
is tuned to your particular fans.

The right-hand side of the page shows live readings: every temperature sensor, the
one currently in use, and the fan's speed, drive level and status flags.

Remember that fans are powered from the ATX supply. With the supply off they do not
turn, and Tank reports no speed.

## Temperature source

Tank can read three sensors:

| Sensor | Where it is |
| --- | --- |
| Onboard | A DS18B20 soldered to the board. |
| Header | An optional DS18B20 that you connect to the [`J7` header](../board/headers.md#j7-external-temperature-probe). |
| RP2040 die | The microcontroller's internal sensor. A last resort. |

**Primary Temperature Source** selects **Onboard** or **Header** as the sensor that
drives the fan curve. The change applies as soon as you save.

If the selected sensor is missing or stops responding, Tank falls back automatically:
first to the other probe, then to the RP2040's internal sensor. The **Active source**
row shows which one is in use right now.

A header probe is worth fitting when the board sits away from the airflow you care
about. Place the probe in the exhaust air behind the disks and select **Header**.

## The fan curve

The fan curve is five points, each pairing a temperature with a fan speed. Between
points, Tank interpolates in a straight line.

The default curve is:

| Point | Temperature | Fan speed |
| --- | --- | --- |
| 1 | 20 °C | 0 % |
| 2 | 30 °C | 20 % |
| 3 | 40 °C | 40 % |
| 4 | 50 °C | 70 % |
| 5 | 60 °C | 100 % |

Rules for editing it:

- Temperatures must be in ascending order from point 1 to point 5.
- Temperatures can be from -40 °C to 125 °C, and speeds from 0 % to 100 %.
- 0 % means the fan is off.

The default curve stops the fans entirely at 20 °C and below. For an enclosure full
of disks you may prefer a floor, for example 30 % at point 1, so there is always some
airflow.

Two settings shape how the curve is applied:

Update Interval
:   How often Tank reads the temperature and adjusts the fan, in milliseconds. The
    default is 5000 (five seconds). The range is 1000 to 60000.

Hysteresis
:   How far the temperature has to move before Tank changes the fan speed, as a
    percentage. The default is 5 %. It stops the fans hunting up and down when the
    temperature sits right on a step.

## Fan characterization

Fans differ. Some stall below a certain drive level, some idle too slowly for the
default tachometer settings to read, and a few respond poorly to the standard PWM
frequency. **Fan characterization** measures the fan you have and sets the controller
up to suit it, so you do not have to work the values out by hand.

### What it does

When you click **Characterize fan**, Tank:

1. checks for a tachometer signal at 50 % and 100 % drive,
2. sweeps the fan from 30 % to 100 % and records the RPM at each step,
3. stops the fan and finds the lowest drive level that starts it again,
4. if the response at the current PWM frequency is flat or erratic, retries at the
   other frequencies.

It then stores, and immediately applies:

| Setting | How it is chosen |
| --- | --- |
| PWM frequency | The one that gave a clean response. |
| Tach edges sampled | Reduced for slow fans so that low idle speeds still read. |
| Tach range | The best resolution that can still read the fan's lowest speed. |
| Minimum drive | The lowest starting level, plus 5 %. |

Afterwards the fan returns to the speed it had before, and the page shows a table of
RPM against drive level.

### Running it

1. Make sure a fan is on **`FAN1`**. It is the only header with a tachometer
   connection, so it is the fan that gets measured.
2. Turn the ATX supply **on**. The fans need power.
3. Click **Characterize fan** and confirm.

A run takes about a minute, and no more than two. The fan runs at full speed for part
of it, and stops briefly for the start-up test. Click **Abort** to cancel.

!!! note "It runs once automatically"
    On a board that has never been characterized, Tank performs one run by itself
    the first time the ATX supply is on after boot. If your fans briefly spin to full
    speed on first power-up, this is why. Run it again by hand whenever you change
    fans.

### Safety limits

Characterization slows and stops the fan, so Tank protects the enclosure while it
runs. A run is abandoned if:

- the active temperature goes above 55 °C, or rises by more than 8 °C,
- it takes longer than 120 seconds,
- the fan controller stops responding,
- no tachometer signal is found.

It will not start at all if the enclosure is already too hot.

### What it cannot detect

The number of tachometer **pulses per revolution** cannot be measured, because it
only scales the RPM figure. Standard fans produce two, which is the default. If the
RPM shown is exactly double or half what the fan is rated for, change **Tach pulses
per revolution** yourself.

Because every header shares one PWM signal, the result is applied to all fans. Mixed
fan models will each respond in their own way to the same drive level, which is one
more reason to use identical fans.

### Resetting

**Reset fan hardware defaults** discards the characterization results and restores
the standard values: 26 kHz PWM, two pulses per revolution, automatic edge selection,
the 500 RPM range and no minimum drive. Your fan curve is not affected.

## Fan hardware settings

These are the values characterization sets for you. The defaults suit any standard
4-wire fan, so change them by hand only for an unusual fan.

| Setting | Meaning |
| --- | --- |
| PWM frequency | Frequency of the speed control signal. Standard 4-wire fans expect 21 to 28 kHz, so use 26 kHz. Some older fans respond better to lower frequencies. The divider next to it lowers the frequency further. |
| Tach pulses per revolution | Pulses the fan emits per turn. Usually 2. |
| Tach edges sampled | How many tachometer edges are timed per measurement. Fewer edges read slower fans, with less resolution. |
| Tach range | The lowest speed that can be reported. Higher ranges give better resolution for fast fans but cannot read slow ones. |
| Minimum drive | The fan curve never drives a running fan below this level, which prevents stalling. A curve value of 0 % still means off. |

## External fan control

**Enable external fan control** turns the fan curve off. Tank then holds whatever
speed it is given through the API, which lets a script on the host set fan speed from
its own data, such as disk temperatures read over SMART.

```bash
curl -H "Authorization: Bearer <token>" -d "percent=60" http://<address>/api/fan/set
```

With external control enabled, nothing on the board will raise the fan speed if your
script stops. The API setting `fan_external_timeout_s` covers that case: if no fan
command arrives within that many seconds, Tank returns to the fan curve until the
next command. It is off by default and is set through the settings API. See the
[API reference](../../api/index.md).

Next: [Console](console.md).
