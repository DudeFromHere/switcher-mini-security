# Switcher Mini: what it knows, what to automate, and how safe it is

Research notes on one Switcher Mini, an Israeli Wi-Fi boiler switch, from public sources and one unit on its owner's own network. December 2026. Findings marked inferred, reported or unknown were not confirmed on that unit.

The Mini announces its full state once a second, unencrypted, to the whole home network. That is enough to stop the boiler the moment the water is hot. It is also very probably enough for any device on the same Wi-Fi to switch the boiler on.

- **Best automation:** when power drops to zero while the switch is on, the thermostat has opened and the tank is hot.
- **Most serious weakness:** the ID and one-byte key needed for local commands are inside that announcement.
- **First step:** keep guests and untrusted gadgets off this Wi-Fi, and keep its auto-off limit short.

## What the unit knows

The unit has no water temperature reading. It knows its switch state, power draw, timers and clock, and the values below come from the tested unit with the boiler off.

| Field | Bytes in the 165-byte packet | Tested unit | Seen in Home Assistant |
| --- | --- | --- | --- |
| On or off | 133–134 | Off | Yes |
| Power, watts | 135–138 | 0 | Yes |
| Time left in this run | 147–150 | 0 | Yes, as shutdown time |
| Auto-off limit | 155–158 | Shown in minutes | Yes, disabled by default |
| Time on | 151–154 | Length of the last run | No |
| Energy counter | 139–146 | Raw number, meaning still open | No |
| Unit clock | 24–27 | Slightly behind the PC | No |
| Name | 42–73 | The name set in the app | Yes |
| Model code | 74–75 | 030f, Switcher Mini | Yes |
| Device ID and login key | 18–20 and 40 | Left out on purpose | Used internally |
| IP address | 76–79 | Local address | Used internally |
| MAC address | 80–85 | Starts 40:91:51, an [Espressif prefix](https://maclookup.app/macaddress/409151) | Yes |
| Setup network name | From 95 | Switcher_Mini_ plus four characters | No |

Byte 12 is a packet counter and the last four bytes are a checksum. Bytes 127–132 and 159–160 are not decoded by anyone yet.

**Time on and the energy counter are the hidden extras.** Their positions come from [code that follows the vendor’s Android app](https://github.com/shaulbarlev/switcher-cloud). The tested unit confirms the first: the broadcast held the same time as the status reply. Neither [aioswitcher](https://github.com/TomerFi/aioswitcher), the open-source library Home Assistant uses, nor Home Assistant reads them from the broadcast.

**The status request** goes over TCP port 9957. It returns the same values plus the stored schedules.

**Local commands** in aioswitcher are on, off, on with a timer, set the auto-off limit (1 hour to 23:59), rename, and create or delete schedules. [Home Assistant](https://www.home-assistant.io/integrations/switcher_kis/) offers all of these except rename and schedules.

**What it cannot tell you:** water temperature, tank level, solar gain or mains voltage. The current in amps is not measured separately, because the library divides watts by 220.

### Where the tested unit differs from the public notes

| Topic | Public notes | Tested unit |
| --- | --- | --- |
| Announcement rate | [About every 4 seconds](https://github.com/TomerFi/aioswitcher/blob/dev/docs/usage_bridge.md) | Every second |
| Port | 20002 or 10002 | 10002 only, which the library labels the newer version |
| Schedule on or off | aioswitcher drops this flag from its results | The raw reply shows it, with its on or off state |

## Boiler automations

Power draw is the most useful signal the unit has. The switch sits in series with the boiler’s own thermostat, so “switch on, 0 watts” means the thermostat has opened. [A shop listing for the Mini](https://www.bug.co.il/brand/switcher/mini/a/smart/switch/for/the/boiler) says the vendor’s app gives an alert at the same moment.

| Idea | What it uses | What it needs |
| --- | --- | --- |
| Switch off and tell you when the water is hot | Watts | Nothing more |
| Skip heating on days with enough solar water | Sunshine and temperature forecast | A few weeks of tuning |
| Heat for a set time | Run timer | Tuning by feel |
| Start heating when you head home | A phone’s location, run timer | The Home Assistant phone app |
| Notice hot water being used | Watts returning while the switch stays on | Longer on-times, so more standing heat loss |
| Notice an ageing element | Watts at the start of each run, over months | A few weeks of history |
| Track real cost | Watts added up over time in Home Assistant | The electricity rate |
| Know the actual temperature | A separate probe in the thermostat pocket | An electrician |

A probe like the one in the last row is [how an Israeli home project](https://github.com/hhaim/hass/wiki/Smart-solar-water-heating-using-Home-Assistant) stops at an exact temperature.

**How long to heat:** a 120-litre tank with a 2,300 W element warms by about 16 °C an hour, before losses. For scale, the Standards Institution of Israel gives [up to three hours for a full 150-litre tank in winter](https://www.sii.org.il/he/lobby/information/electricalproducts/).

### Safety limits to keep

- **The unit’s own auto-off:** it runs on the unit itself, so it still works if Home Assistant or the internet is down.
- **A timer on every start:** use the timer action and never a plain “on”.
- **A Home Assistant guard:** the second example sends an off command after 70 minutes.
- **The boiler’s thermostat:** set it to about 60 °C. The Standards Institution advises no higher because of scalding. The CDC advises [storing hot water above 60 °C](https://www.cdc.gov/control-legionella/php/toolkit/potable-water-systems-module.html) because of Legionella, which short heats never reach, so an occasional full heat makes sense.

No software can open a relay whose contacts have welded shut. Home Assistant would not show it either, because the library reports 0 watts whenever the unit says it is off. Only a separate meter on the boiler circuit would.

### Two examples for Home Assistant

These assume a unit named Main boiler, so change the entity names first. They were run in a Home Assistant 2025.12 test copy with simulated readings, not against a real boiler. Save each one as its own file in a packages folder.

**1. Switch off when the tank is hot**

```yaml
input_datetime:
  boiler_last_hot:
    name: Boiler last reached thermostat
    has_date: true
    has_time: true

automation:
  - id: boiler_reached_thermostat
    alias: Boiler reached its thermostat
    triggers:
      - trigger: numeric_state
        entity_id: sensor.main_boiler_power
        below: 50
        for: "00:03:00"
      - trigger: state
        entity_id: switch.main_boiler
        to: "on"
        for: "00:05:00"
    conditions:
      - condition: state
        entity_id: switch.main_boiler
        state: "on"
        for: "00:05:00"
      - condition: numeric_state
        entity_id: sensor.main_boiler_power
        below: 50
    actions:
      - action: switch.turn_off
        target:
          entity_id: switch.main_boiler
      - action: input_datetime.set_datetime
        target:
          entity_id: input_datetime.boiler_last_hot
        data:
          datetime: "{{ now().strftime('%Y-%m-%d %H:%M:%S') }}"
      - action: persistent_notification.create
        data:
          title: Boiler
          message: >-
            The element stopped drawing power, so the switch is off.
            If the water is cold, suspect the element or thermostat.
```

**2. Guard for long runs, night starts and a changed limit**

Set the limit in the last trigger to your own auto-off limit, here 61 minutes. Enable the auto-off sensor in Home Assistant first, because it is off by default.

```yaml
automation:
  - id: boiler_guard
    alias: Boiler guard
    triggers:
      - trigger: state
        entity_id: switch.main_boiler
        to: "on"
        for: "01:10:00"
        id: too_long
      - trigger: state
        entity_id: switch.main_boiler
        from: "off"
        to: "on"
        id: turned_on
      - trigger: numeric_state
        entity_id: sensor.main_boiler_auto_off
        above: 61
        id: limit_raised
    actions:
      - choose:
          - conditions:
              - condition: trigger
                id: too_long
            sequence:
              - action: switch.turn_off
                target:
                  entity_id: switch.main_boiler
              - action: persistent_notification.create
                data:
                  title: Boiler
                  message: On for over 70 minutes. Sent an off command.
          - conditions:
              - condition: trigger
                id: turned_on
              - condition: time
                after: "23:00:00"
                before: "04:30:00"
            sequence:
              - action: persistent_notification.create
                data:
                  title: Boiler
                  message: Switched on during the night.
          - conditions:
              - condition: trigger
                id: limit_raised
            sequence:
              - action: persistent_notification.create
                data:
                  title: Boiler
                  message: The unit's own auto-off limit was raised above 61 minutes.
```

### Before you rely on it

- **Check the watts on the first run.** A V2 owner saw [impossible readings of up to 42 kW](https://github.com/home-assistant/core/issues/196896). The reading should be close to the rating on the boiler’s sticker.
- **Update Home Assistant to 2026.12.3 or later.** Newer Switcher firmware can announce by multicast, and [the fix for that](https://github.com/TomerFi/aioswitcher/pull/994) reached Home Assistant in that release.
- **Use one scheduler.** Leave the unit’s own schedule disabled while Home Assistant runs the boiler.

## Security

Local control has no real authentication. The unit broadcasts the device ID and login key that commands need, so joining the Wi-Fi is effectively the only barrier.

| Weakness | Evidence | Standing |
| --- | --- | --- |
| Local commands need only the ID and a one-byte key | [aioswitcher](https://github.com/TomerFi/aioswitcher) lists the Mini as needing no token, and [a Mini owner](https://github.com/home-assistant/core/issues/196329) reports it working both ways over port 9957 | Reported for the model. On the tested unit, a timed on command from a PC on the same network worked |
| ID, key, name and state are broadcast in the clear | Captured from the tested unit, where they were enough to read status and schedules | Confirmed on the tested unit |
| The packet “signature” is a CRC with a fixed, public key | aioswitcher’s signing code | Confirmed in code. It catches errors, not forgery |
| The older phone ID and device password are not checked | [The original researchers](https://github.com/NightRang3r/Switcher-V2-Python) say so for V2 and Touch firmware, and aioswitcher sends zeros for both | Confirmed for V2 and Touch, inferred for the Mini |
| The key has only 256 possible values | It is one byte | Confirmed. Whether the unit limits guesses is untested |
| The app’s cloud link is plain TCP, scrambled with a fixed key shipped in the app | [One developer’s reverse engineering](https://github.com/shaulbarlev/switcher-cloud), checked by its author on another Switcher model | Reported by one source |
| The account password could be recovered on that link | The login message uses the same fixed key | Inferred from that code |
| Setup mode sends the home Wi-Fi password without encryption | The researchers’ V2 setup script | Confirmed for V2, inferred for the Mini |
| Firmware signing | [Automatic updates exist](https://switcher.co.il/%D7%A9%D7%90%D7%9C%D7%95%D7%AA-%D7%95%D7%AA%D7%A9%D7%95%D7%91%D7%95%D7%AA-2/), and I found no public analysis of them | Unknown |

The cloud finding conflicts with the vendor’s [Google Play listing](https://play.google.com/store/apps/details?id=com.ogemary.smarthome&hl=en_NZ), which says data is encrypted in transit. The finding covers the phone app’s link. I found no public analysis of the link between the unit itself and the server.

### What an attacker could do

- **On the same Wi-Fi:** very probably turn the boiler on or off, raise the auto-off limit to 23:59 and add a schedule. Schedules are stored on the unit and [run without internet](https://switcher.co.il/%D7%A9%D7%90%D7%9C%D7%95%D7%AA-%D7%95%D7%AA%D7%A9%D7%95%D7%91%D7%95%D7%AA-2/), so blocking its internet later would not remove them. They could also learn the household’s routine from the once-a-second state.
- **In control of the vendor’s server:** switch the boiler remotely, since the app already works that way. If updates are not signed, they could also load their own firmware and gain a foothold in the home network. That last part is inferred.
- **Listening between the phone and the server:** probably recover the Switcher account password, and with it control from anywhere.
- **Not possible from the network:** bypassing the boiler’s mechanical thermostat or the circuit breaker. The realistic harm is wasted power, wear, scalding-hot water at the thermostat’s setting, or no hot water.

### Known CVEs

I found no CVE that names Switcher, M.D.S Wireless Technologies or Ogemray. That comes from web searches, because the NVD database’s own search was out of reach. No CVE means that nobody filed one, not that the design is sound.

The closest match is in the Wi-Fi chip. [Espressif’s 2019 advisory](https://www.espressif.com/en/Security_advisories_about_Zero_PMK_installation_and_beacon_crash) covers three bugs, and one of them, CVE-2019-12588, lets a nearby attacker crash an ESP8266 with bad beacon frames. The older V2 uses that chip. The tested Mini has an Espressif address range registered in June 2021, after those fixes, but its exact chip and firmware base are unknown.

## Fixes, in order

The first two cost nothing and break nothing. The third removes the cloud risk, at the price of the vendor’s remote features.

- **Keep untrusted devices off this Wi-Fi.** Put guests, TVs and cheap gadgets on a guest network. This closes the easiest route in.
- **Keep the auto-off limit short, and watch it.** The second example warns you if it changes. An attacker has to raise it to run the boiler for long.
- **Control it through Home Assistant over a VPN, then block the unit’s internet access.** Do it on the home router, for the unit’s address, once Home Assistant has worked for a week.
    - **Stops working:** the app away from home, push alerts, Alexa and Google, and automatic updates.
    - **Keeps working:** Home Assistant, the app’s LOCAL mode at home, and schedules on the unit.
    - **Watch for:** clock drift. Without internet the clock may drift, or be lost after a power cut.
- **Move it to its own network for smart devices.** Allow only the Home Assistant server to reach it on TCP 9957, and let its UDP 10002 packets reach it. Those packets don’t cross networks by themselves, so the simplest way is to give that server an address on that network too. This needs a router that supports separate networks.
- **Use a password for the Switcher account that you use nowhere else.** Assume it can be read in transit.
- **If you want real authentication, replace the switch.** A relay running open firmware such as ESPHome or Tasmota can use encrypted or password-protected control. It has to be rated for the boiler’s load and fitted by a licensed electrician.

## Origin and known problems

Switcher is an Israeli brand, and its software platform most likely comes from a Chinese maker, Ogemray.

| Part | What is known | Standing |
| --- | --- | --- |
| Company | [M.D.S Wireless Technologies Ltd.](https://startupim.com/company/switcher), Tel Aviv, registered in April 2013 | Public profile |
| Platform | The Android app’s ID is com.ogemary.smarthome, and [its code refers to Ogemray](https://github.com/shaulbarlev/switcher-cloud). [Shenzhen Ogemray Technology](https://fccid.io/YWT) makes Wi-Fi modules and smart plugs | Strong inference, no statement found |
| Hardware maker | Not stated on the pages I read | Unknown |
| Wi-Fi chip | Espressif, from the unit’s address range | Confirmed. Exact model unknown |
| Older V2 inside | [A 2019 teardown](https://giddi.net/posts/inside-a-switcher-v2-part-1-overview/) found an ESP8266, an N76E003 controller, an HLW8012 power meter and a 16 A relay | Confirmed for V2 only |
| Rating | [Up to 16 A and 3,500 W, double-pole](https://www.netocontrol.com/_files/ugd/30f8a1_6360ea53957d460583357c55e66a3233.pdf) | Product catalogue |
| Approvals | Standards Institution of Israel, and Ministry of Communications number 51-57234 | Claimed in the same catalogue |
| Server location | No public source found | Unknown |

### Problems owners report

Heat and relay failures are the pattern to take seriously, though most reports concern the older V2. These are owner reviews, and nobody has verified the causes.

| Model | Rating on Zap | What owners describe |
| --- | --- | --- |
| [V2](https://www.zap.co.il/ratemodel.aspx?modelid=964679) | 2.5 of 5, 52 ratings | Several burned-out units, one report of a burning smell and fire (February 2022), one of welded relay contacts (July 2024), Wi-Fi setup trouble |
| [Touch](https://www.zap.co.il/ratemodel.aspx?modelid=1023639) | 3.5 of 5, 16 ratings | Two burned-out units, dropped connections |
| [Mini](https://www.zap.co.il/ratemodel.aspx?modelid=1071339) | 3 of 5, 2 ratings | One owner’s switch and its replacement both stopped heating (January 2021). The other was happy after almost two years |

I found no recall notice for any Switcher product. If the Mini’s front feels hot, smells or discolours during a run, switch it off at the breaker and call a licensed electrician.

Users in Home Assistant’s issue list also report [lost control after an address change](https://github.com/home-assistant/core/issues/134329). Reserving a fixed address for the unit on the router avoids that.

## Open questions

| Question | How to settle it |
| --- | --- |
| Does the unit accept on and off with only the ID and key? | Check exactly what a working command contains, on your own unit |
| What does the energy counter count? | Compare it before and after one full run |
| Broadcast or multicast? | Look at the destination address of one packet. Only multicast makes the Home Assistant version matter |
| Which firmware does it run? | The app’s device page may show it. No decoded packet field does |

## Sources

Public pages were read on December 23, 2026, some as copies stored earlier. The unit’s readings come from one unit.

- **Protocol:** [aioswitcher](https://github.com/TomerFi/aioswitcher), [Switcher-V2-Python](https://github.com/NightRang3r/Switcher-V2-Python), [switcher-cloud](https://github.com/shaulbarlev/switcher-cloud)
- **Home Assistant:** [Switcher integration](https://www.home-assistant.io/integrations/switcher_kis/), issues [196329](https://github.com/home-assistant/core/issues/196329), [196896](https://github.com/home-assistant/core/issues/196896) and [134329](https://github.com/home-assistant/core/issues/134329)
- **Vendor:** [questions and answers, in Hebrew](https://switcher.co.il/%D7%A9%D7%90%D7%9C%D7%95%D7%AA-%D7%95%D7%AA%D7%A9%D7%95%D7%91%D7%95%D7%AA-2/), [product catalogue, in Hebrew](https://www.netocontrol.com/_files/ugd/30f8a1_6360ea53957d460583357c55e66a3233.pdf), [app on Google Play](https://play.google.com/store/apps/details?id=com.ogemary.smarthome&hl=en_NZ)
- **Hardware and maker:** [V2 teardown](https://giddi.net/posts/inside-a-switcher-v2-part-1-overview/), [Ogemray’s FCC filings](https://fccid.io/YWT), [address prefix lookup](https://maclookup.app/macaddress/409151), [Espressif advisory](https://www.espressif.com/en/Security_advisories_about_Zero_PMK_installation_and_beacon_crash)
- **Company:** [startupim profile](https://startupim.com/company/switcher)
- **Boilers:** [Standards Institution of Israel, in Hebrew](https://www.sii.org.il/he/lobby/information/electricalproducts/), [CDC on Legionella](https://www.cdc.gov/control-legionella/php/toolkit/potable-water-systems-module.html), [solar boiler project](https://github.com/hhaim/hass/wiki/Smart-solar-water-heating-using-Home-Assistant), [Open-Meteo](https://open-meteo.com/en/docs?past_days=1)
