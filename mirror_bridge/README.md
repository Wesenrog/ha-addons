# Mirror Bridge

Publishes label-selected Home Assistant entities to MQTT with discovery, so the
remote mirror needs no YAML and the Pi needs no restarts.

**Status: in production.** It is the mirror - the statestream block, the
dispatcher automations and the mirror's MQTT YAML have all been removed. It publishes
over two hundred entities by label: every heating
zone with its status and cancel button, the thermostats with their battery and
temperature sensors, away with its return time, a schedule editor through a
relay, the ventilation and cooling controls and their timers, and the lights
and Hue scenes of several rooms.

## Why it exists

The first version of the mirror expressed membership as *configuration*: an
entity appeared in `mqtt_statestream`'s include list, in two dispatcher
automations, in a seed automation and in the mirror's `mqtt:` block. Four files
that had to agree, which is why `tools/gen-mirror.py` exists. Worse,
`mqtt_statestream` reads its include list only at startup, so every added entity
cost a core restart.

Here membership is *data*: apply the `mirror` label to an entity and it is
mirrored. Add `mirror-rw` and it is writable. Remove the label and it disappears
from the mirror, discovery and all. No file is edited, nothing is deployed and
nothing restarts.

Per-entity details are not configured either - unit, device class, icon,
temperature limits and available modes are read from the source entity's own
attributes at publish time.

## What has to change, and when

| Action | What it takes |
|---|---|
| Mirror an entity | apply the `mirror` label |
| Make it writable | also apply `mirror-rw` |
| Stop mirroring it | remove the label |
| Support a new *class* (covers, locks) | extend `classes.py`, bump the version, update the add-on |

`classes.py` is the only file that needs touching for a new class. Everything
else is generic.

### Classes it knows

| Source domain | On the mirror | Writable form |
|---|---|---|
| `input_boolean`, `switch` | `binary_sensor` | `switch`, on/off |
| `binary_sensor`, `sensor` | same, with all attributes as JSON | read-only |
| `climate` | `climate` | hvac mode and target temperature |
| `light` | `sensor` (brightness) | `light`: on/off, brightness, colour temperature, colour, effects |
| `button` | not mirrored | `button`, press |
| `scene` | not mirrored | `scene`, activate |
| `input_number` | `sensor` | `number` in the helper's range and step |
| `timer` | `sensor` with duration, remaining and finishes_at | read-only |
| `lock` | `binary_sensor`, device class `lock`; only `locked` reads as locked | read-only |
| `input_button` | not mirrored | `button`, press |
| `sensor` named in `relays` | `sensor` | `sensor` with all attributes, and a JSON command relayed to a topic |
| `input_datetime` | `sensor` | `text` in the helper's format, checked as a real date and time |
| `text` | `sensor` | `text` held to the source's pattern and length |

A light's writable form is decided per entity from its `supported_color_modes`:
an on/off bulb gets no brightness slider, and one without `color_temp` gets no
temperature control. A colour light (xy, hs or rgb) gets colour, sent and
reported as xy - Hue's own form, and an attribute Home Assistant reports for
every colour light - and a light with an `effect_list` gets its effects, checked
against that list. The MQTT light takes its colour mode from whichever of colour
temperature and colour it heard last, so the one the source is in is published
last. A read-only light stays a sensor because the MQTT light platform requires
a command topic.

A **relay** is for a program whose interface is a sensor and a command topic
- a schedule editor whose state is the sensor's attributes, say. The add-on's
`relays` option names the sensor and the topic (`"sensor.x=prog/command"`),
and the sensor needs the writable label as well, so the label stays the
authorisation and the option says where commands go. On the mirror the sensor
carries all its attributes, and a JSON object (at most 16 KB) sent to its
command topic is published unchanged and unretained on that topic. Only the
shape is checked here: the program behind the relay must check every command
itself, since anyone who can call `mqtt.publish` on the mirror can send one.

A scene, like a button, is mirrored only when writable: it has no state worth
showing. Activating it calls `scene.turn_on`, so a Hue dynamic scene starts in
its static form.

## Design notes worth keeping

- **Membership is the authorisation.** Every command is checked against the
  current membership set before a service is called, so the mirror can only
  actuate what carries `mirror-rw`. A command naming any other entity is
  rejected, whatever the mirror sends.
- **Validation reads the entity, not a config file.** A setpoint is clamped to
  the device's own reported `min_temp`/`max_temp`, and a mode must appear in its
  own `hvac_modes`. Nothing to keep in sync when a device reports different
  limits.
- **Attributes are published as plain text.** `mqtt_statestream` publishes
  string attributes JSON-quoted (`"idle"`) while numbers arrive bare, which
  forces decode templates on the consuming side. Publishing plain values removes
  that mismatch entirely.
- **Removal is clean.** An empty retained payload on the discovery topic makes
  Home Assistant drop the entity along with its registry entry - the thing YAML
  cannot do, and the reason the instance this was built for once had 12 968
  orphaned entities to clear out. It holds across restarts too: at every start
  the add-on reads back what the broker still holds under the discovery prefix
  and `<base>/state/`, and clears whatever belongs to no current member - a
  label taken off while it was down, or the platform an entity had before the
  writable label changed it. Under a shared discovery prefix only configs it
  wrote itself are touched.
- **Live means three things.** Each entity is available only while all of
  three topics say `1`: `<base>/link`, the tunnel, published by the mosquitto
  bridge; `<base>/state/_bridge/alive`, the add-on itself, `0` by its MQTT
  will, on a clean stop and while Home Assistant is away; and the entity's own
  `available`, `0` while the source is unavailable. A source that is unknown
  is unknown on the mirror (`None` as the state) - except a writable text or
  date and time, whose pattern has no unknown, and which is unavailable
  instead. The words `unavailable` and `unknown` never go out as a state.
- **No secrets are configured.** `services: ["mqtt:need"]` has the Supervisor
  inject broker credentials, and `homeassistant_api: true` provides
  `SUPERVISOR_TOKEN` for the websocket API.

## Verified on the live system (2026-09-17)

- The Supervisor token has the rights for `config/entity_registry/list` and
  `config/label_registry/list`.
- `entity_registry_updated` fires for a label applied through the UI, so
  membership really is live: labelling an entity published its discovery and
  state within about eight seconds, with no restart and no file edited.
- Removing the label retracted both, leaving nothing behind.
- Presentation is read from the source entity, not configured: a battery sensor
  arrived with `device_class: battery` and `%`, a temperature sensor with
  `device_class: temperature` and `°C`, and the thermostat with its own
  `hvac_modes`, `min_temp`, `max_temp` and `target_temp_step`.
- Publishing attributes as plain text works as intended - `hvac_action idle`
  rather than `"idle"` - so no decode template is needed anywhere.
- Cost of watching every `state_changed` event on a busy instance: **0.26% CPU
  and 24.5 MB**. The concern that this would be expensive was unfounded.

## The mqtt:need collision (resolved 2026-09-17)

`services: ["mqtt:need"]` did not work at first. The Supervisor injects username
`addons` with a generated 64-character password, while the Mosquitto add-on's
`logins` option defined a *manual* `addons`/`addons` account. The manual password
wins in the broker's password file, so the Supervisor's own credential was
refused and the add-on sat in a reconnect loop.

Fixed by giving each consumer its own account and freeing `addons` for the
Supervisor:

| Account | Used by |
|---|---|
| `zigbee2mqtt` | Zigbee2MQTT, set in its **add-on options** |
| `il2bridge` | IL2 Bridge add-on options |
| `amsreader` | the AMS reader hardware - left untouched |
| `addons` | the Supervisor service account, now unshadowed |
| `homeassistant` | Home Assistant core, via the add-on's own auth |

`mqtt_user`/`mqtt_password` remain as options for the case where the injected
credentials cannot be used; left empty, `mqtt:need` is used, which is now the
configuration in force.

## Also verified (2026-09-17)

- **The command path, including its refusals.** On/off and climate setpoint and
  mode all work; a setpoint of `2` clamped to the device's own minimum of 4;
  `DROP TABLE` and an invalid mode `banana` were rejected; and commands aimed at
  a labelled-but-read-only entity and at an unlabelled entity were both refused
  with `not writable`. Membership really is the authorisation.
- **Reconnection, both sides.** A Home Assistant restart produced
  `502 -> retry 4s, 8s, 16s -> reconnected` with membership restored, and a
  broker restart produced `reconnected - re-announcing every mirrored entity`.

## Naming

Entity names reproduce the source's own structure rather than its already
composed friendly name. Home Assistant builds a display name from a device plus
the entity's short name, and the Pi already works that way: a Zigbee2MQTT
thermostat sensor carries `original_name: "Temperature"` under a device named
"Radiator gang 2. etasje", while a thermostat itself carries
`original_name: None`, meaning it takes its device's name outright.

So each mirrored entity is published under a device derived from its **source
device**, with `has_entity_name: true` and the short name, and Home Assistant
composes exactly what the Pi shows. Entities with no device on the source -
helpers, template sensors - are published without one and keep their own name.

The earlier approach sent the composed friendly name *and* stapled a single
synthetic "Pi mirror" device on top, so Home Assistant composed a second time
and produced `sensor.pi_mirror_radiator_gang_2_etasje_temperature`, "Pi mirror
Radiator gang 2. etasje Temperature". The length was double composition, not
verbosity.

`default_entity_id` ties the mirror's entity_id to the **source entity_id** -
the mirror's domain, the source's object id: `input_number.fan_day_speed`
becomes `number.fan_day_speed` - not to the display name, so ids stay
predictable when names change. (Up to 0.8.0 this was `object_id`, which Home
Assistant deprecated and now ignores; entities first registered then got
name-derived ids, and keep them until renamed as below.)

**Renaming an existing entity does not move its entity_id.** Home Assistant
keeps deleted registry records and restores the previous entity_id when the same
`unique_id` reappears, so deleting and recreating an entity is not enough - it
comes back with its old id. Renaming through
`config/entity_registry/update` with `new_entity_id` is the way to move one.

## Option, not built: an overrides file

Names currently follow the Pi exactly. If a name should differ on the mirror -
shorter, or simply different - the intended mechanism is a declarative overrides
file rather than renaming in the mirror's own UI:

```yaml
# /addon_configs/<slug>/overrides.yaml, kept in version control
devices:
  "Radiator gang 2. etasje": "Gang"     # shortens every entity on that device
entities:
  sensor.viftehastighet:
    name: "Vifte"
    icon: mdi:fan
```

Why a file rather than the UI. A rename made in the mirror's interface is stored
as a registry override that permanently wins over discovery - which means the
two mechanisms cannot be mixed, because the file silently stops having any
effect for that entity. It is also invisible to this repository, unreviewable in
a diff, and lives only on the instance that is meant to be the disposable half
of the pair. A file deployed from version control is version-controlled,
diffable and reproducible if the mirror is ever rebuilt.

Why device-level overrides matter most: one line shortens every entity on that
device, which is where the length actually comes from.

Implementation sketch: the add-on polls the file's mtime, and on change
re-announces affected entities - no restart, no Home Assistant reload. Changing
a *name* updates in place; changing an entity_id additionally requires the
registry rename described above.

## Installing

From this repository, like the other add-ons here: add
`https://github.com/wesenrog/ha-addons` under Settings -> Add-ons -> Add-on
Store -> three dots -> Repositories, then install Mirror Bridge. A new version
arrives as an ordinary add-on update once its `config.yaml` version is on
`main`.

## Options

| Option | Default | |
|---|---|---|
| `label`, `label_rw` | `mirror`, `mirror-rw` | the labels that make an entity mirrored and writable |
| `base_topic` | `mirror` | state and command topics, `<base>/state/...` and `<base>/cmd/...` |
| `discovery_prefix` | `mirror/discovery` | the mirror's MQTT discovery prefix |
| `device_name` | `Pi mirror` | unused since 0.3.0, when the synthetic device went; read and ignored |
| `relays` | empty | a list of `"sensor.x=topic"` (see Classes above) |
| `mqtt_user`, `mqtt_password` | empty | only when the Supervisor's injected credentials cannot be used |
| `log_level` | `info` | |

## Bridge and mirror configuration

The discovery subtree has to reach the mirror, and the mirror has to be told to
look for it:

- add `topic mirror/discovery/# out 1` to the `mirror_state` bridge connection
  in `mirror/pi-bridge.conf`, next to `topic mirror/state/# out 1` (which
  carries the add-on's liveness topic as well as the states)
- set the mirror's MQTT `discovery_prefix` to `mirror/discovery` in its
  integration options
