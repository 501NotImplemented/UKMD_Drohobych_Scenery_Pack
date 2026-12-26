# UKMD Drohobych Scenery

Drohobych (Дрогобич) airfield, Lviv Region, Ukraine, for **X-Plane 12** and **Microsoft Flight Simulator 2024**: the control tower, the outbuildings, the parachute rack, the entrance gate and the weather station, modelled for this airfield.

| | |
|---|---|
| Code | UKMD |
| Position | 49.367 N, 23.568 E, 879 ft |
| Runways | 03L/21R asphalt, 900 x 21 m; 03R/21L grass, 600 x 20 m |
| Stands | two on the asphalt apron, two on the grass by the tower, one helipad |
| Frequency | 118.350 |

Do not use this scenery for real-world navigation.

## About the airfield

The airfield lies by the village of Pochaievychi, about 4 km from the centre of Drohobych and 11 km from the spa town of Truskavets.

- **Beginnings.** It opened in 1940 as a military airfield with a stone surface, which no longer exists. It also handled mail.
- **Passenger flights.** On 7 February 1958 a regular service to Stanislav (now Ivano-Frankivsk) began: ten passengers, 35 minutes. Later there were flights to Lviv, Ternopil and Lutsk.
- **Recent years.** In 2013 the Karpaty resort in Truskavets leased the airfield and started sightseeing flights. Parachute jumps were made here from 900 and 3200 m, and in July 2020 the 80th Air Assault Brigade trained here.

The asphalt runway takes light aircraft of up to 10 tonnes, such as the An-2, An-28 and L-410.

Sources, in Ukrainian: [Wikipedia](https://uk.wikipedia.org/wiki/%D0%94%D1%80%D0%BE%D0%B3%D0%BE%D0%B1%D0%B8%D1%87_%28%D0%B0%D0%B5%D1%80%D0%BE%D0%B4%D1%80%D0%BE%D0%BC%29), [Zmistovno: history of the airfield](https://web.archive.org/web/20190630045713/http://zmistovno.com.ua/?p=2564), [d-nk.com.ua on the lease](https://web.archive.org/web/20190809232427/https://d-nk.com.ua/aerodrom-zapracyuye-povnocinno/). They describe the airfield as it was before 2022.

## Screenshots

**X-Plane 12**

![Airfield from the air: asphalt runway 03L/21R, apron and the grass runway beside it](docs/overview.jpg)

| | |
|---|---|
| ![Control tower with the red porch](docs/tower.jpg) | ![Entrance gate with the airfield's name](docs/gate.jpg) |
| ![Tower, sheds and the access road](docs/yard.jpg) | ![Field from the road side, with the sheds on the left](docs/field.jpg) |
| ![Apron with the taxi line](docs/apron.jpg) | ![Aircraft at a stand, with the service ladder behind it](docs/stand.jpg) |
| ![Threshold of runway 03L](docs/runway.jpg) | ![Entrance gate at sunset](docs/sunset.jpg) |

The ground imagery, the town and the traffic around the airfield come from other add-ons (XP Map Enhancement, simHeaven). The aircraft are not part of the package.

**Microsoft Flight Simulator 2024**

![Airfield from the air: asphalt runway, apron and the village behind them](docs/msfs_overview.jpg)

| | |
|---|---|
| ![Control tower with the red porch](docs/msfs_tower.jpg) | ![Entrance gate with the airfield's name](docs/msfs_gate.jpg) |
| ![Tower, sheds and the fuel truck](docs/msfs_yard.jpg) | ![Sheds along the access road](docs/msfs_sheds.jpg) |
| ![Weather station](docs/msfs_weather_station.jpg) | ![Asphalt apron with a taxi line, a tow bar and an aircraft at its stand](docs/msfs_stand.jpg) |
| ![Threshold of runway 03L](docs/msfs_runway.jpg) | ![The airfield at dusk](docs/msfs_night.jpg) |

The parked aircraft and the ground crew are placed by the simulator and are not part of the package.

## Install

Download the file for your simulator from the [latest release](https://github.com/501NotImplemented/UKMD_Drohobych_Scenery_Pack/releases/latest).

### X-Plane 12

1. Unpack the `Drohobych_Scenery_Pack` folder from `UKMD_Drohobych_XPlane12_<version>.zip` into `X-Plane 12/Custom Scenery`.
2. Install [UA_Airfields_Library](https://github.com/501NotImplemented/UA_Airfields_Library/releases/latest) 1.0.0 or newer (2.1 GB), also into `Custom Scenery`.
3. Restart X-Plane. In `scenery_packs.ini` keep the airfield above simHeaven, orthophotos and meshes. If you do not find it by UKMD, search for its Gateway ID, `XUK001B`.

### MSFS 2024

1. Unpack the `uaairfields-airport-ukrh` folder from `UKMD_Drohobych_MSFS2024_<version>.zip` into the `Community` folder.
2. Restart the simulator and look for **UKRH** on the map. No libraries are needed.

> **MSFS uses the wrong code for this airfield.** The correct code is **UKMD**, but MSFS 2024 gives it to another airfield, Ladan, and lists Drohobych as `UKRH`. An add-on cannot rename an airfield whose code is already in the simulator, so the MSFS version keeps `UKRH`. In X-Plane 12 the code is UKMD.

If you have an older copy of the folder, replace it completely.

## Differences in the MSFS version

The MSFS version is generated from the X-Plane one, so the layout is the same. Some parts cannot be copied as they are:

| In X-Plane | In MSFS |
|---|---|
| Objects and the fence of the standard X-Plane library | Similar objects from UA_Airfields_Library, or simple models made for this package, in the same places |
| Forests, bushes and single trees | MSFS vegetation of a similar kind; the exact trees differ |
| The floodlight on the tower lights the ground at night | The lamp glows but does not light the ground; the windows stay dark |
| Elevation 879 ft | 898.5 ft, to match the MSFS terrain |

Not carried over: the air start unit, the airport beacon, the painted marks of the grass runway and the worn tracks in the grass. Taxi routes for AI and ATC are included but have not been tested.

## Repository

- `X-Plane 12/Drohobych_Scenery_Pack`: the ready pack with its WED project (`earth.wed.xml`)
- `MSFS 2024/ua-airfields-ukrh`: the project for the MSFS 2024 SDK. Build it with `fspackagetool ua-airfields-ukrh.xml`; the built package is in the release only.

## Licence

GNU GPL version 3, see [LICENSE](LICENSE), except the third-party parts listed in [CREDITS.md](CREDITS.md).
