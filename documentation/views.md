# Views

halo has eight views, and the icons on the left switch between them. The button in the
top right corner fills the screen. On a phone you can add halo to the home screen and use
it like an app.

The screenshots are from May 2026. They lack the icons of the battery and radar views,
and some details have changed since.

## Temperature

![The temperature view: cloudy and 9 degrees, a seven-day chart of temperature, rain and solar forecast, and four cards below it](screenshots/main.png)

The weather card shows the current weather and the next four parts of the day. Tap it to
open a chart of the coming week, with the expected solar production as bars. A day gets a
bar only when the forecast covers nearly all of it, and today's bar disappears at noon.

Below the weather are cards for outdoors (`ulkona`), indoors (`sisällä`) and the porch
(`kuisti`). Indoors and the porch show the average of their sensors, while outdoors shows
the coolest one, which is the one in the shade. An arrow means that the temperature has
changed by at least half a degree in the last two hours, and a double arrow at least two
degrees. Tap a card to see each sensor. The fourth card shows the current solar power, and
it is hidden if SolisCloud isn't set up.

## Energy

![The energy view: 6.06 kW from the sun, of which 5.58 kW goes to the grid and 0.48 kW to the house, with the battery idle at 91 percent](screenshots/energy.png)

From top to bottom, the view has:

- today's and tomorrow's spot prices by the hour, including VAT
- the flow of power between the panels, the battery, the house and the grid
- a summary of where today's solar energy went
- a chart of the last 24 hours, 7 days or 30 days
- income from the reserve market (`reservimarkkina`)

halo doesn't fetch the reserve-market income. A separate program has to write it to the
`reserve_*` tables in halo's database, and no such program is included.

## Lights

![The lights view: twelve Hue rooms as buttons, two of them lit](screenshots/lights.png)

Each Hue room is a button. Tap it to switch the lights on or off, or hold it and drag
sideways to dim them. Zones aren't shown.

## Motion

![The motion view: a list of sensors, two of them reporting motion now, each with the time it last changed](screenshots/motion.png)

The list has one row for each motion sensor, or for each group of sensors and lamps that
share an automation in the Hue app. The switch turns a row on or off. Open the row to
change the sensitivity, and how dark it must be before motion turns on the lights. These
changes are saved on the bridge, so they also apply in the Hue app.

## Batteries

All battery-powered Hue devices are listed here with the weakest first. A device turns
red when its battery should be replaced.

## Radar

The map plays the last hour of rain and the next 12 hours of the forecast. Drag the
slider to move in time, or hold a finger on the map and then swipe.

## History

![The history view: the temperature of ten sensors over 24 hours](screenshots/history.png)

Choose 6 hours, 24 hours, 7 days or 30 days. Outdoor sensors are drawn in blue, the porch
in green, and indoor sensors in purple and red. The chart stays empty until you
[turn on the history](setup.md#keep-a-history).

## Settings

![The settings view: a search field for the location, a button that uses the current position, and the version](screenshots/settings.png)

Set the house location here, by address or from the device's position. The line below it
is the version that is running.

## Share a screenshot

Add `?demo=1` to the address to replace the names of sensors, rooms and devices with made-up
ones, such as `anturi 042`, and to hide the name of the location. Each made-up name stays
the same from one screenshot to the next. The radar view still shows a map centred on your
house, so leave that one out. In this mode the weather card also gets buttons for trying
out the weather animations.
