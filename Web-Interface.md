# Web Interface (experimental)

The heat pump's controller also serves a local web interface, *WEM Lokal*. It
shows values Modbus does not carry: the refrigerant circuit (pressures,
temperatures, superheat, valve openings), compressor speed and counters,
target and actual output, the flow rate, energy statistics to three decimals
including the yearly totals, and the heating power limit. The
integration reads them in a second entry beside the heat pump. It sets three
settings: the heating power limit, on an Evoblock each heating circuit's
minimum flow temperature, and, once switched on, the hot water modulation.
Nothing else is written.

This part is experimental. The controller's web server is slow and now and
then answers with an incomplete page: on the tested WBB about one first
answer in five came
broken, and one immediate retry rescued nearly all; on an Evoblock WEB 13/20
7.9 % of 9 280 requests came incomplete and 0.9 % failed. Upstream
issue #159 reports web interfaces that crashed and impaired the controller
until a power cycle; the cause is unproven. The integration therefore asks
little and pauses on its own when the answers go wrong, until they come right
again.

## Switching it on

1. **Switch the web server on** at the heat pump's display. It sits in the
   OEM level, which opens from the same password entry as the installer level
   (*Fachmann-Ebene*); the PIN decides which level opens. On a WBB, PIN 11
   opens the installer level and PIN 21 the OEM level. In the
   OEM level, set *Settings → Webserver* to on, and change nothing else
   there: that level also holds the settings the heat pump runs by.
   Menu names may differ on other controllers or firmware.
2. **Set a login.** Open `http://<address of the heat pump>/` in a browser.
   On the first visit the page asks you to set a user name and a password;
   there are no default credentials. These two go into the integration.
3. **Keep the web interface's language on Auto, German or English.** The web
   interface has a language setting of its own, *Einstellungen › Allgemein ›
   Sprache* (*Settings › General › Language*), with Auto, Deutsch and English;
   Auto served German to the integration. The web interface shows its texts
   in that language, and a text value, such as the diverter valve position,
   keeps the controller's wording and so changes with it. The
   integration finds its pages and values by their titles in German and
   English; with another language the dialog names the menu entries it could
   not find and asks about the language.

The integration knows the pages of a WBB and of an Evoblock, and tells them
apart by the version row of Info › Wärmepumpe. An Evoblock lacks the EVI rows,
the valve openings and some other refrigerant rows of a WBB, shows the
compressor in Hz and adds the power output, the water pressure and its own
version row. It is known from two captures of a WEB 13/20, at a standstill and
running, with its titles in German: set to English it is not supported yet, and
writing the power limit has not been tried on it. Where its menus list them,
an Evoblock entry also reads a heating circuit's page and the 2nd heat
generator's (*2. WEZ*) under Info, and the settings pages of its heating
circuits and of the hot water, see [What it reads](#what-it-reads).

Another model may show other values on its pages (forum screenshots of a
WSB6 do); the dialog then says the controller is not supported yet.
In either case - a language that
has to stay, or a model the integration does not know - see
[Capturing the titles](#capturing-the-titles) below.

## Adding it

The web interface belongs to a heat pump entry, so set the heat pump up
first: the dialog offers *Web interface of a heat pump* only once a heat pump
entry exists. Then *Settings → Devices & services → Add integration →
Weishaupt Modbus → Web interface of a heat pump*, pick the heat pump and
enter the web interface's user and password. A heat pump has one web
interface entry: the list offers only heat pumps that have none yet.

- Logging in, finding the pages and reading each once can take several
  minutes when the controller answers slowly; the dialog shows its progress
  meanwhile and logs out again afterwards.
- Pages the controller serves only half are searched once more before the
  dialog asks you to try again a little later; a page of values that shows
  none of its titles counts as served half. Values shown empty or twice, and
  a menu entry shown twice, are searched once more as well and then named,
  with a request to try again.
- A page that lacks a title the sensors need, or shows a value in a unit
  they do not know, is named in the dialog with those titles: that
  controller is not supported yet.
- A page only some pumps show (a heating circuit's, the 2nd heat
  generator's, the settings pages, the modulation) is kept only when it reads
  whole. One that lacks a title, or comes half, or with a value the
  integration reads blank or twice also when searched once more, is left out
  instead of failing the
  dialog; so are two heating circuits the controller links to one address.

The entry takes the heat pump's address and follows it when the heat pump
entry is reconfigured; when the heat pump entry is deleted, it stops.
*Reconfigure* takes a new user and password and searches the pages again; a
refused login asks for a new one by itself.

**Web interface only.** To read only the web interface, for example from a
second Home Assistant beside one that polls the heat pump over Modbus,
disable the heat pump entry afterwards: *⋮ → Disable* on the entry itself.
Disabling only its devices leaves the entry connecting over Modbus at every
start. The web interface keeps working without it.

### Options

| Option | Default | Range | Meaning |
|---|---|---|---|
| Interval of the heat pump page | 5 min | 1 - 60 min | How often *Info › Wärmepumpe* is read |
| Interval of the statistics | 15 min | 1 - 60 min | How often *Info › Statistik* is read |
| Interval of the heating settings | 15 min | 1 - 60 min | How often *Wärmepumpe › Heizen* is read |
| Interval of the heating circuit page | 15 min | 1 - 60 min | How often *Info › Heizkreis n* is read; only where the entry reads it |
| Interval of the 2nd heat source page | 15 min | 1 - 60 min | How often *Info › 2. WEZ* is read; only where the entry reads it |
| Interval of the settings pages | 15 min | 1 - 60 min | How often *Heizkreis n › Einstellungen* and *Warmwasser › Einstellungen* are read; only where the entry reads them |
| Settings written per day | 10 | 0 - 100 000 (0 = no limit) | How many settings it may write a day, all three together |
| Read and set the hot water modulation | off | on or off | Reads *Wärmepumpe › Modulation* once an hour and offers it as a choice to set; only where the entry found that page |


## What it reads

On a WBB, 46 sensors with the pump's values, on an Evoblock 39 (more with the
pages below), and on both
the heating power limit as a number, five sensors about the polling itself and
two counting the settings written, on a device of their own, *WH Web interface*
(with the heat pump's postfix). Once switched on, the hot water modulation
joins them as a choice. The list below and the one under
[Entities](Entities#web-interface), with each page and title, are a WBB's.
An Evoblock has no intermediate pressure, one superheat value, no valve
openings and fewer refrigerant temperatures, its compressor frequency in place
of the speed, the version of its WEB CPU in place of the WWP-EC one, and the
power output and the water pressure besides. On both, the dynamic switching
difference reads unknown while the setting of that name is off: a WBB then left
the row out, and the Evoblock's manual says it does too.

Where an Evoblock's Info menu lists them, its entry reads two more pages,
four sensors in all: the lowest-numbered heating circuit's page for the
outdoor temperature averaged for the heating curve (*AT Mittelwert*, *AT
Langzeitwert*; one Evoblock showed them alike on every circuit), and *2. WEZ*
for the switching cycles of each heating rod stage (*Schaltspiele E1*, *E2*). Modbus carries
neither. The dialog keeps such a page only when it reads it whole; an entry
added with 2.1.1 or earlier, or with a beta before 2.1.2b3, reads them after
*Reconfigure*. A WBB lists these pages
too, but their rows have not been seen there, so a WBB entry does not read them.

An Evoblock's entry also reads the settings pages, searched one menu further
down, where the menus list them:

- *Heizkreis n › Einstellungen* for each heating circuit Info lists: the
  minimum flow temperature as a number to set (see
  [Setting values](#setting-values)), and three sensors: the maximum flow
  temperature, the demand increase (*Anforderungsüberhöhung*) and the SG
  Ready raise (*SG Ready Anhebung*). Modbus carries none of them.
- *Warmwasser › Einstellungen*: one sensor, the hot water's system operating
  mode (*Systembetriebsart*), which says whether the heating circuits run on
  while the hot water loads (*Parallel*) or wait (*Vorrang*).

So an Evoblock entry has 43 sensors with both Info pages, three more for each
heating circuit's settings page and one more for the hot water's. These pages
have been seen in German only, on circuits 2 and 3 of a WEB 13/20. They share
one interval in the options. An entry added with 2.1.1 or earlier, or with a
beta before 2.1.2b3, reads them after *Reconfigure*.

On a WBB and an Evoblock, *Wärmepumpe › Modulation* sets the heat pump's
output while the hot water loads: Automatik, or a fixed 50 to 100 % in steps
of 5. The option *Read and set the hot water modulation* is off by default;
switched on, it adds the choice *Hot water modulation* and reads the page
once an hour, as it costs a page more. Adding the entry, *Reconfigure* and a
new login check whether the controller offers the page, and the option is
offered only where it does: an entry added with 2.1.1 or earlier, or with a
beta before 2.1.2b3, shows it after *Reconfigure* once.

- **Readings**: setpoint temperature, dynamic switching difference, pump M1
  speed, flow rate, diverter valve position, target and actual output, eight
  refrigerant circuit temperatures, low, intermediate and high pressure,
  three superheat values, three valve openings, compressor speed, operating
  hours, starts and defrost cycles.
- **Statistics**: the thermal and electrical energy of today, this month and
  this year to three decimals, and the performance factors of the year and
  overall.
- **Diagnostic**: the heating switching difference, the two controller
  software versions and the outdoor unit variant.
- **Settings**: the heating power limit, 10 to 100 %; on an Evoblock each
  circuit's minimum flow temperature; once switched on, the hot water
  modulation.
- **Settings written** (diagnostic): in total and today, carried over
  restarts and shown while the polling is paused. A save the controller
  turned away is taken back, so the total can drop by one.
- **The polling itself** (diagnostic): the answer time, which is the slowest
  answer since the round before - a setting written in between counts too -
  and the counts of requests, logins, pages that came incomplete and failed
  reads. A failed read is one the web interface failed; an error in the
  integration itself is not counted there. The counts carry over restarts, so
  Home Assistant's statistics show over weeks whether the web interface
  answers more slowly or serves more incomplete pages. They stay shown while
  polling is paused.

The *Name topic prefix* and *Name device prefix* options of the heat pump
entry name the values and the settings like their Modbus siblings, with the
short name of the matching pump device, such as `WP_` or `ST_`, and the prefix
in front; the sensors about the polling and the settings written keep their
names.

**How a value is read.** A value counts only in the unit the page shows for
it; anything else reads unknown. The page shows an idle power or speed, and
an SG Ready raise set to none, as `Aus` (in English an idle power as `off`),
which reads 0 there and unknown on
any other number; a text value keeps the word. It shows the setpoint
temperature as `--` while nothing is demanded, which reads 0 °C like the
Modbus setpoints, in the statistics too, but without a `demand` attribute;
any other `--` reads unknown.

## Setting values

Three settings can be set at the controller. Nothing else is ever written
through the web interface.

- The number *Heating power limit* sets *Wärmepumpe › Heizen ›
  Leistungsbegrenzung* (*heat pump › heating › output limit* in English),
  10 to 100 % in steps of one.
- On an Evoblock, the number *Heating circuit n minimum temperature* sets
  *Heizkreis n › Einstellungen › Minimaltemperatur*, the circuit's minimum
  flow temperature: from 10 °C up to the circuit's maximum flow temperature,
  in steps of 0.5 °C. Until a reading shows that maximum, the number goes up
  to 70 °C.
- Once switched on in the options, the choice *Hot water modulation* sets
  *Wärmepumpe › Modulation*: Automatic, or 50 to 100 % in steps of 5.

For all three:

- A change waits 5 seconds for further changes, so several changes in quick
  succession make one write, of the last value; each setting waits on its
  own. A change made while a write runs is written after it.
- The write reads the setting's page and its form fresh, sends the form once
  and reads the page back. A form that does not match the value shown is
  asked for once more; it sends nothing when the form still does not match or
  does not offer the new value. The modulation's page is its
  own form: only that form counts, before the save and after it, and another
  one served in its place is neither read nor sent. A value the controller
  already shows is not written, also once the daily limit is reached.
  Neither is a setting whose row on the page
  shares its link with another row: which of the two the form would save
  cannot be told.
- A value off the steps (a power limit that is no whole percent, a minimum
  temperature off the half degrees) is refused before anything is sent.
- The number or choice shows a value only once the controller shows it, and
  unknown while its page has no reading or polling is paused. It stays
  available, so a value can be set without a reading. A refused or failed
  write says why: the daily limit reached, polling paused, the login refused,
  the entry reloading after pages were left out, a form that could not be
  read, did not match the value shown or does not offer the value, a save
  that ended in an expired session (try again), a save whose outcome is
  unclear (check the value after the next reading), or another value read
  back.
- The save is never repeated. When its outcome is unclear, the next reading
  shows what the controller holds.
- Each write is treated like an EEPROM write: the three settings share the
  daily limit in the options, 10 settings written a day by default. A save
  the controller turned away because its session had ended does not count.

## How gently it asks

- **One request at a time**, at least 5 seconds apart, each limited to 20
  seconds. The gap holds between everything that asks one heat pump's web
  interface, a dialog's visit and the running entry included. While
  *Reconfigure* or a new login checks the web interface, the entry's polling
  rounds start no page of their own; a setting you set still goes out.
- **Never at the same moment as a Modbus request** from this integration to
  the same heat pump (see [How Data Updates](How-Data-Updates#polling)).
- **It stays logged in.** It logs in again when the controller has dropped the
  session, renews the session once a day, and logs out when the entry is
  unloaded or Home Assistant stops.
- **The first round**, a login and the three main pages, takes at least 20
  seconds, five requests 5 seconds apart, and each further page the entry
  reads adds at least 5 seconds; on the project's WBB it
  took 25 to 50 seconds, longer when a page had to be asked for again.
  It runs after the entry has started, so Home Assistant's
  start does not wait for it; the sensors show unavailable until it is done.
- **A page that arrived whole but wrong** is asked for once more. After a
  timeout, a broken connection, an error status or a session dropped right
  after the login, nothing more is asked in that round, and no page before
  the shortest page interval has passed: not by an update requested by hand,
  and not after a write. A write that meets one of these gives the same rest.
  A setting you set during the rest still goes out.
- **Failures in a row.** A page that fails keeps its values once; the second
  failure in a row makes them unavailable; the third pauses polling and
  raises a repair notice. A failed page is asked for again only after its own
  interval. The notice names the page and why; for a page that came wrong,
  the titles it lacked, showed blank or showed twice, or their number when
  there are more than five.
- **While paused**, only that page is asked again: after 15 minutes, or after
  the shortest page interval if that is longer, then at waits doubling from
  there up to 2 hours. When it comes whole, polling resumes and the notice
  goes by itself; the other pages show values again once they are read anew.
  Reloading the entry resumes at once. An error in the integration itself
  counts as a failure too.
- **New page addresses.** The controller may give its menus new codes; a
  page's old address then brings the overview instead. The integration
  searches its pages again from that overview by itself, at most once per
  update round, and keeps the new addresses. A page it does not find again
  fails like any other; should that pause polling, the repair notice asks for
  *Reconfigure*, which searches every page anew.
- **Pages it cannot tell apart.** A page not found again whose old address
  another page now has is left out, and so is the modulation when it is not
  found again: its form's fields cannot tell which setting owns an address
  the controller gave to another. Switched off, the modulation goes without
  a reload or a notice, and switching it on needs *Reconfigure*. Otherwise
  the entry reloads
  without them and writes nothing until it has, and a repair notice names
  them and asks for *Reconfigure*; the other pages and Modbus go on. Pages
  stored at one address are left out the same way when the entry starts; if
  a page the entry must read is among them, the entry does not start until
  *Reconfigure*.
  A circuit's settings page counts only under that circuit's own main menu,
  as the page shows it: the settings of every circuit show the same rows,
  and nothing is read or set from a page under another circuit's menu.
- **A refused login** stops polling at once and asks for the login again. Any
  other failed login, such as the controller reporting its database out of
  reach, counts like a failed page.
- **A write** of a setting asks nothing of a round between its
  reads, its save and its read-back; a round waits for it. Its reads count in
  the polling counts like a round's, but its failures do not pause polling.

## Privacy

The user and password are stored in Home Assistant's configuration and sent to
the heat pump only, as plain HTTP: the controller offers nothing else, so keep
it on a network you trust. The diagnostics download leaves them
out, and the page addresses the entry stores. After a pause, the reason it and
the repair notice give is the kind of failure and its cause, such as
`Unreachable (TimeoutError)` or `Unreachable (HTTP 500)`, never a page address
or a value the controller sent; for a page that came wrong, the titles it
lacked, showed blank or showed twice, such as `Broken (missing: Hochdruck)`.
Of each page it holds only the values the sensors show.

## Capturing the titles

A language that has to stay, or a model the integration does not know: open
an [issue](https://github.com/Varitras/weishaupt_modbus/issues) so that it can
be added. The integration needs the controller's menu and value titles, and
`tools/webif_capture.py` in the repository collects them.

- Download the repository (*Code → Download ZIP*) and unpack it on a computer
  in the same network. On Windows double-click `tools\webif_capture.bat` and
  enter the heat pump's address: no Python is needed. On its first start it
  downloads the official portable Python from python.org (about 11 MB) into
  `tools\python`, checks it against the checksum python.org publishes and runs
  nothing else; nothing is installed, and deleting that folder removes it,
  together with a `python-setup-…` folder a broken-off start may leave.
  A `tools\python` folder it did not put there is left alone: move it away
  first.
  Elsewhere run `python tools/webif_capture.py <address of the heat pump>`
  (Python 3.10 or newer).
- It asks for the user and the password and opens six pages. It finds the menu
  entries the integration reads by their codes, else by their German titles,
  else you pick them by number and confirm each pick; Reset, Service and the
  time programs are never offered on the controller the tool was built for. On
  another one it knows them by their codes only, so check each title before
  you confirm a pick.
- Then it opens up to seven pages the integration reads on some pumps only:
  the first heating circuit's and the 2nd heat generator's pages under Info,
  the first circuit's and the hot water's menus and settings pages, and
  *Wärmepumpe › Modulation*. It finds them by their German titles alone and
  leaves out any it does not find, without asking: their menus list Reset too.
- When the controller serves a page half or does not answer, it rests a minute
  and goes on, ten times at most: a run takes one to two minutes, one the
  controller keeps failing up to about an hour. A page it needs that answers
  "not found" twice ends the run with a request to report it.
- The file it writes holds the titles, the values of the pages the
  integration reads, the choices the modulation offers (not the one set), and
  which of the seven pages it left out (because it was not shown, could not
  be read or answered "not found"). On those seven it
  keeps a value only as a number with its unit and writes any other text,
  such as a name given to a circuit, as `(text)`; one that does not fit
  twice is left out. The tool adds no address, credentials or page address,
  and the file lands in the current folder (`tools` when the batch file is
  double-clicked). The values are what those pages show: check the file for a
  serial number, an access code, a network address or a name before you
  attach it to the issue.
