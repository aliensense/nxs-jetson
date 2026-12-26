# aliensense,nxs-csi2 — the NXS camera door node

The `nxs-csi2-tegra` driver serves a camera door of the NXS Device Interface:
a sensor head behind an NXS Pod, which runs the camera personality and
applies every request under the sensor's register hold, or an NXS Camera
that serves the interface from its own logic. The kernel never addresses a
sensor. It reads the camera door, a register map behind a 16-bit register
pointer: the header, its region table and the description through the paged
window. It commits the parameter rows in their units through their `STAGED`
cells and `COMMIT`, as the NXS Device Interface manual defines (the `nxs`
documentation set, `nxs-device-interface.md`). The door's client is
`nxs-csi2-core`; the constants are `nxs-csi2-map.h`, generated from the
interface's one source.

## Node

```
nxs_csi2_cam1_a: nxs_csi2_cam1@33 {
    compatible = "aliensense,nxs-csi2";
    reg = <0x33>;
    ...
    mode0 { ... };
    mode1 { ... };
};
```

## Properties

The node's `reg` is the camera door's host address: `0x31` on a port the
device shares with the host, and behind an NXS Hub the alias the link's
serializer maps it to, one above the NXS Pod's main door (link A `0x33`, link B
`0x35`). Each `modeN` child carries the standard tegracam properties. The
driver reads `active_w`, `active_h`, `max_framerate` and `framerate_factor`
of every mode node at probe and builds its frame-format table from them,
since the map answers only once the NXS Hub's link is up. There is no register
width and no control table: the device holds the sensor's laws.

| Property | Type | Meaning |
|---|---|---|
| `aliensense,passive` | boolean | The stream reaches this host while another host owns the NXS Hub's control bus. The driver never transfers on I²C, builds its formats from the mode nodes, creates no row control, and a session changes nothing on the device |

The host tool generates the node (`nxs compose`) from the personality the
device carries. The mode nodes are the port's pool, the modes of every
camera the port may boot. The map serves the one camera behind the
door. Each mode node lists the cameras it belongs to in
`aliensense_sensors_pool`, a semicolon after each name, and the door serves
its camera's name in its `IDENTITY` record. At the first session the map
answers, the driver leaves out the mode nodes of other cameras and checks
the rest against the map's rows by width, height and bit depth. A node or a
door that names no camera is checked as before. One info line names the
map's modes that no mode node of this camera reaches, by value, size and
depth, and no session can select them:
`no device-tree mode reaches camera map modes 0 (1032x776 at 10 bits), 2 (2064x1552 at 12 bits)`.

Two cameras of one pool may serve one size at one depth. A session on the
other camera's mode node runs, and the driver warns, since the capture stack
paces the session by that node's rates and line length:
`mode0 is framos,imx335's, and this door serves framos,imx900: its rates and its line length are not this camera's, ask for mode1`.

The generator writes a passive node for a port whose NXS Hub another host
owns, with `aliensense,passive`, the same mode nodes and the same port
wiring as an active node, and no other difference.

## V4L2 controls

The standard tegracam controls act through the map's rows:

| Control | Row | What the driver commits |
|---|---|---|
| `gain` | `GAIN_MDB` | the control value in the mode's `gain_factor` units, as millidecibels |
| `exposure` | `EXPOSURE_US` | the control value in the mode's `exposure_factor` units, as microseconds. Under the fast trigger a row the pulse width sets takes no value: the device paints its `STEP` 0, and the core leaves it out of the commit |
| `frame_rate` | `FRAME_PERIOD_US` | the period of the control's rate at the mode's `framerate_factor`, as microseconds. Under a trigger the pulse period is the frame period: the device paints the rate row's `STEP` 0, and the core leaves it out of the commit |
| `group_hold` | `COMMIT` | the rows staged inside a hold commit together when it closes; outside a hold each control commits on its own |
| `sensor_mode_id` | `MODE` | the map's row of the mode node's width, height and bit depth, run in standby when the map runs another |

The core adds a control for each row the framework does not map, with one
id on every host (`V4L2_CID_USER_BASE + 0x2000` upward). It adds one more
that holds the gain row's value in effect:

| Control | Row | Values |
|---|---|---|
| `Trigger Mode` (`0x00982900`) | `TRIGGER` | a menu of the row's trigger codes: Free Run 0, Fast Trigger 1, Sequential Trigger 2, a code the row lacks skipped. It reads the conversion in effect back, so one the host tool made shows |
| `Test Pattern` (`V4L2_CID_TEST_PATTERN`) | `TEST_PATTERN` | a menu of the row's codes, Disabled first |
| `Black Level` (`0x00982901`) | `BLACK_LEVEL_DN` | an integer at the row's range |
| `Temperature` (`0x00982902`) | `TEMPERATURE_DC` | a volatile read-only integer, deci-degrees Celsius |
| `Gain In Effect` (`0x00982906`) | `GAIN_MDB` | a read-only integer in mdB, not volatile, on the row's bounds with a step of 1. It holds the gain the last read of the rows or the driver's last commit left. A commit between a session's `set_mode` and its stream start reaches the control at the next read of the rows. The framework's `gain` stays the capture stack's |
| the row's name (`0x00982910` plus the row index) | a custom row | an integer at the row's range, or an integer menu of its values; read-only when the row is |

The stream gate is the host tool's: `nxs up <port>` starts the sensor and
`nxs down <port>` parks it, so a capture session commits no `STREAM` row.

## The commit

The driver commits only while a capture session is open on the node's link. A control set with no session open, tegracam's defaults at probe among them, is held and committed at the next session's start (the Interface Description's phase rule).

A commit is the six steps of the NXS Device Interface manual §8, under the host bus lock from the first read to the last. The driver reads `STATE` and `DESCRIPTOR_EPOCH` in one header read, since a `COMMIT` written while BUSY or INERT is ignored and a moved epoch renumbers the rows. It writes the `STAGED` cells of the rows it names, adjacent rows in one write, and the door paints `RUN_MS` for them. It reads `RUN_MS`, writes `COMMIT` 1 alone and sends nothing for `RUN_MS`. Then it reads `STATE` once: READY, or FAULT with the errno in `ERROR`, and BUSY is the device's failure. A staging write the bus cut ends with `COMMIT` 2, which discards the staged rows.

Every transfer is one try, so a NAK is a silent address or a fault. One commit per frame is the budget.

The driver also runs each commit window a program asks for on `/dev/nxs-door`, under the same bus lock. A window runs at the node's address or at the NXS Pod's main door one address below it. A door not read yet is read at the request first. A window at the node's address that ends READY moves the rows: the driver reads them again, and the core's controls follow. A window at an epoch the driver did not read the door at reads no row. A passive node runs no window.

An NXS Pod's main door takes a window on the header's `STAGED` cell and row capacity while its camera door serves no personality. The `nxs` tool's host package ships the node's udev rule, which gives `/dev/nxs-door` the camera buses' group, `i2c`, and mode 0660.

The door is read at probe where the NXS Pod answers, else at the first capture
session. A door whose `MAP_ID` is not 0xC4, whose `DOOR` is not 2, or whose
`RELEASE` names a later MAJOR refuses the probe, whatever its MINOR. A door of
an earlier MAJOR keeps its camera with a warning and is read at the first
capture session too, since the `nxs` tool updates its NXS Pod when it brings
the port up. An NXS Pod of release 1.2 serves no `RELEASE`, and the warning
names it 0.0.0. A session that meets it before the update ends with
`EPROTONOSUPPORT`. A door whose `DESCRIPTOR_EPOCH` moved since it was read is read again at the next
session. A map still INERT, with no personality run yet,
leaves the controls inert until the next session; a control set meanwhile
waits and commits at the next session that finds the map configured.
