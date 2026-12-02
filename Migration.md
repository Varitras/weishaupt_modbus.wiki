# Migration

## Upgrading from 1.x

Up to 1.x the integration opened its connection to the controller itself, with
its own reconnect logic and block planner. Since 2.0 it asks Home Assistant's
`modbus` integration for a *unit* on the connection to the controller's
address. Home Assistant keeps one connection per endpoint and serialises
everything that goes over it, so two entries of this integration, or another
integration asking for the same endpoint, queue up behind one link. A hub from
the YAML `modbus:` configuration is *not* part of that: it opens a client of
its own. The wire is handled by the
[modbus-connection](https://github.com/home-assistant-libs/modbus-connection)
library, which Home Assistant installs with its `modbus` integration.

**Upgrading:** update Home Assistant to 2026.9.0 or later first, then install
2.0 or later and restart. Existing 1.x entries migrate on first start; an entry
keeps the host and port you configured. If the controller does not answer
during setup, Home Assistant retries.

If you first added your heat pump with an upstream 2.0 prerelease (RC0, RC01
or QUICK_TEST), keep a Home Assistant backup before switching. Such an entry
starts, but those releases named their entities differently: they are
created anew, with new entity IDs and without their history, and automations
or dashboards have to point to the new ones. The old entities stay listed as
no longer provided; delete them once nothing uses them. With two heat pumps
set up that way, delete the second entry and add it again with a device
postfix of its own; otherwise it starts with almost no entities. The
migration also removes the prerelease's web-interface login and the heat
pump's MAC address from the entry.

### What stays

- The entities, their unique IDs and history - except the web-interface
  entities of 1.x, which the migration removes together with the stored
  web-interface login (their empty devices go too since 2.1.2b1, also from an
  entry migrated before), and except where the
  recorder notices below say otherwise.
- The entity IDs you chose. One exception: an ID of the three relabelled
  second-heat-source counters that ends in the old label, such as
  `..._switching_cycles_e_heating_2`, takes the new label - also when you
  chose it, unless another entity already holds that ID; then it keeps the old
  one and the log says so.
- The shipped power map you selected. A power map of your own has to be
  compiled once (see [How Data Updates](How-Data-Updates#a-map-of-your-own)); until then the
  heating power reads unknown. Keep it in `<config>/weishaupt_modbus/kennfeld/`,
  which updates leave alone; an update through HACS deletes a map kept in
  the integration's own folder.

### What is gone

The web-interface scraping of 1.x with its settings, this integration's own
`pymodbus` requirement, the `pygal` requirement (the preview picture is drawn
by the compile script, not at runtime), its reconnect and back-off logic, and
the five-register block limit: the controller serves each address band in one
read.

### What is new

A switch beside every setpoint the controller can switch off, the *Options*
dialog (poll interval, EEPROM write warning and limit) and the write counters.
Apart from the three relabelled second-heat-source counters, nothing existing
is renamed. Prefix and device postfix can no longer be changed after setup.

### Changed state strings

An automation that matched on an old one needs the new name; Home Assistant
raises no notice for them.

| Register | Value | Was (1.x) | Is |
|---|---|---|---|
| Operating status (30006) | 0 (undefined) | `system_operationmode_pvmode` | `system_operationmode_undefined` |
| Operating status (30006) | 10 (utility lock) | `system_operationmode_sgtariff` | `system_operationmode_evu` |
| Operating status (30006) | 37, 39 (heating, hot water in SG-Ready mode) | `..._heating_sgr`, `..._hotwater_sgr` | `..._heating_sgr3`, `..._hotwater_sgr3` |
| Heat pump operation (33101) | 0 (undefined) | `heatpump_operationmode_pvmode` | `heatpump_operationmode_undefined` |
| Heat pump operation (33101) | 36 | `heatpump_operationmode_bereitschaft` | `heatpump_operationmode_regenerativ` |
| Heat pump operation (33101) | 37, 39 | `..._heating_sgr`, `..._hotwater_sgr` | `..._heating_sgr3`, `..._hotwater_sgr3` |

The 1.x names are those of the fork point. The codes follow Weishaupt's 2025 data-point list, where 0 is
"undefined", 10 the utility lock and 36 "regenerative".

### Recorder notices after the upgrade

The recorder raises a notice once per sensor whose statistics changed; open
*Developer tools → Statistics* to settle each:

- **A changed unit on the three relabelled second-heat-source counters** (hours
  and cycles had swapped names) and on a few unit-less rows (an empty unit
  became none): choose to update the unit of the recorded statistics - the
  history is the register's and stays.
- **H1.2 to H1.5** read off/on now and keep no long-term statistics: delete
  their old statistics.
- **A removed state class on the seven "... yesterday" energy sensors:** a
  yesterday's value is no growing total, so they keep no long-term statistics
  any more. Delete their old statistics; the matching "... today"
  sensors keep them.

## Upgrading within 2.x

**From 2.0.0 or 2.0.1 to 2.0.2 or later**

- **SG-Ready 1 and 2 (35101, 35102)** showed their input as a number, 0 or 1;
  they now read off and on, states `w2_status_aus` and `w2_status_ein`.
  Their long-term statistics end there; the recorder notes this
  once per sensor.
- **Settings the controller only reports, and registers without a known
  meaning,** moved to the *Diagnostic* category; they no longer appear on automatically generated dashboards.
- **A power map of your own compiled before 2.0.2** carries its file name in
  the picture's title; compile it again with `pygal` installed if that name
  should not be public.

**From 2.0.2 to 2.1**

- **Reported setpoints (room, flow and hot-water setpoint)** read 0 °C while
  the controller demands nothing; 2.0.2 showed unknown. An automation that
  waited for `unknown` should look at the `demand` attribute instead (see
  [How Data Updates](How-Data-Updates#special-values)).
- **Heating circuits are compared with the controller's setup** at every load,
  with a repair notice where they differ (see
  [Installation and Setup](Installation-and-Setup#heating-circuits-your-choice-against-the-controllers)).
- **Devices of heating circuits switched off in the entry are removed** when
  the entry loads. Switched on again, the circuit comes back with its names,
  entity IDs and history.
- **The integration is named "Weishaupt Modbus"** everywhere, and some display
  names changed (English "Error" and "Hydraulic separator temperature",
  several Dutch names). Entity IDs stay as they are.
- **Operating hours and switching cycles of the second heat source** are
  totals since 2.1.0b3; up to 2.1.0b2 they were averaged. That older statistic
  stays in the database, but graphs no longer show it. In the first minutes
  after the update Home Assistant may list a *mean type changed* notice for
  them; it goes by itself with the next statistics run - do not delete the
  statistics for it.
- **A counter reading 0x8000 or 0xFFFF, a percentage from 101 up, and a
  performance factor below 5 kWh of electricity** read unknown (see
  [How Data Updates](How-Data-Updates#special-values)).
- **The write counters are kept with the entry**, no longer in their sensors.
  2.1.0 took over the counts the sensors held, but the way it read them fails
  on Home Assistant 2026.11; updating straight to 2.1.1 or later, they start
  over at 0.

**From a 2.1 beta with the web interface (2.1.0b1 to 2.1.0b3)**

- **From 2.1.0b1 or 2.1.0b2 straight to 2.1.1 or later**, the write counters
  start over at 0, as they do coming from 2.0.2.
- **The heating power limit of the web interface** was a sensor until 2.1.0b2
  and is a number now. The entry removes the sensor from the registry when it
  loads; automations that read `sensor.…heating_power_limit` move to the
  number. Its history stays in the recorder: *Developer tools →
  Statistics* lists its long-term statistics as having no state and offers to
  delete them.
- **The web interface pauses instead of stopping** after three failures in a
  row and resumes by itself; its repair notice is a warning now (see
  [Web Interface](Web-Interface#how-gently-it-asks)).

**From 2.1.1, or a 2.1.2 beta before 2.1.2b3, to 2.1.2**

- **The input configurations H1.2 to H1.5** show each input's function, such
  as *HK block*, instead of a number, and are named *Conf. Input*. Their
  entity IDs stay. An automation, template or dashboard condition comparing
  their state needs the new value: for 3, `io_konf_3` is now `io_konf_in_3`.
  *Developer tools → States* shows the value each entity has now.
- **The input configurations of SGR1, SGR2, DE1 and DE2** show the function
  for 33 to 36 (2nd heat source, compressor lock, power limitation with and
  without lock) instead of the number: for 36, `36` is now `io_konf_in_36`.
  20 and 21, which a WBB's function lists do not offer, now show as numbers:
  `io_konf_in_20` is now `20`, `io_konf_in_21` is now `21`.
- **The web interface's new pages and the modulation switch** come to an
  existing web interface entry after *Reconfigure*.

**From 2.1.1 or any 2.1.2 beta to 2.1.2**

- **A power map of your own:** before you update, copy it (and its `.svg`)
  out of `custom_components/weishaupt_modbus/kennfeld/` into
  `<config>/weishaupt_modbus/kennfeld/`; an update through HACS replaces the
  integration's folder. Maps in the new folder are offered and kept (see
  [How Data Updates](How-Data-Updates#a-map-of-your-own)).
- **The limit temperature of the 2nd heat source** (44104) gets a switch
  *Limit temperature active* and the range -25 to 40 °C; set to off at the
  controller, its number no longer becomes unavailable.
- **The PV power setpoint** (40002) no longer counts toward the daily write
  limit.
- **The heat output of a WEB 13/20** is calculated with the minimum curves of
  its power map and reads higher at part load; its history shows a step.
- **Names:** in Dutch the operating status is *Bedrijfsstatus* and the SG
  Ready inputs *SG-Ready 1/2*; in German the buffer temperature is
  *Puffertemperatur*. Entity IDs stay.
- **The web interface's settings written (total)** can drop by one when the
  controller turns a save away.
- **The H1 inputs** (*Input H1.2* to *H1.5*) read off/on instead of a
  temperature that never had a value. Delete their old statistics under
  *Developer tools → Statistics*.
- **The power map picture for a dashboard card** is no longer copied by
  default. A picture card that shows it stays empty until you switch on
  *Copy the power map picture for a dashboard card* in the entry's options
  (see [How Data Updates](How-Data-Updates#the-preview-picture)).
- **The buffer temperature** (33110) reads unknown instead of 0.0 °C where
  no buffer sensor is fitted.
- **A pump that keeps the 2nd heat source temperatures at 44102-44104** (seen
  on a WWP LS) can now be set up; before, its setup never finished. Its EP1/EP2
  configuration entities are removed. On 1.x the
  entity *Limit temperature* of such a pump showed and set the DHW bivalence
  temperature: its history jumps once, and an automation that sets it should
  be checked (see [Entities](Entities#which-entities-your-heat-pump-gets)).
