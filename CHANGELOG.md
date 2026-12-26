# Changelog

All notable changes to the NXS kernel package for NVIDIA Jetson: the modules, the fixed overlays and the package itself. The format follows Keep a Changelog. A version is the Jetson Linux release the package is built for and the NXS version, `<l4t>+nxs<X.Y.Z>`. The package's version adds the build's Debian revision, `-<n>`. The release section of a tag `<l4t>+nxs<X.Y.Z>` is `[<l4t>+nxs<X.Y.Z>]`, dated when the tag is cut. A candidate's tag, `<l4t>+nxs<X.Y.Z>rc<n>`, publishes the same section.

## [Unreleased]

## [39.2.1+nxs1.4.0]

### Changed
- The package carries the camera map header of NXS 1.4.0. The drivers read a camera door, commit and offer their controls as the package of NXS 1.3.0 does.
- The camera map header names the trailer record types NXS 1.4.0 added: `BODY` 18, `DRAWING` 19 and `BUILT_IN` 31. The drivers read none of them.
- The version `nxs-csi2-core` declares names the interface layout it reads and the release it was built from, `layout 1.4, release 1.4.0`.
- The package's Debian revision is 4, so its version is `39.2.1+nxs1.4.0-4`. dpkg orders it above `39.2.1+nxs1.4.0-1` to `-3` of the candidates `39.2.1+nxs1.4.0rc1` to `rc3`, and above `39.2.1+nxs1.3.0-1`. A board that ran a candidate takes it with the next `nxs install`.
- The package is on the release page `39.2.1+nxs1.4.0` of `aliensense/nxs-jetson`. The release page `39.2.1` keeps the package of NXS 1.3.0.
- `nxs-csi2-tegra` names the camera map's modes that no device-tree mode reaches, by value, size and depth, in one info line. No session can select such a mode. The line replaces the count of the tree's modes against the map's.
- `nxs-csi2-tegra` warns when a session runs a device-tree mode of another camera of the port's pool. The line names both cameras and the mode to ask for. Such a session ran by the other camera's frame rates and line length with no word of it. The driver tells the modes apart by the camera each one names, no longer by size and depth alone.

### Fixed
- A camera behind an NXS Pod of release 1.2 comes up after the host's update without a second restart. The camera door of release 1.2 names no `RELEASE`, so it reads 0.0.0. `nxs-csi2-tegra` keeps the camera with a warning that names both releases. `nxs` then updates the NXS Pod at the port's start, and the door is read again. Without the fix the driver refused such a camera at the restart that ends the update, because the NXS Hub kept its power and the link stayed up. Both cameras of the port then stayed dark until another restart. The package of NXS 1.3.0 refuses it the same way. A session started before the NXS Pod is updated ends at once with `EPROTONOSUPPORT`. A door of a later MAJOR is refused as before.

## [39.2.1+nxs1.3.0] - 2026-11-18

### Added
- `nxs-csi2-core` registers `/dev/nxs-door` at load. A program asks it for one commit window at an NXS Pod's camera door or main door with `NXS_DOOR_COMMIT` of `nxs-door.h`. The driver holds the I2C adapter's lock from the window's first read to its verdict, so no other transfer lands inside it. The request is 32 bytes and a row 8 on every architecture, with at most 64 rows and a floor of one byte of milliseconds. A door the driver has not read yet is read at the request first. The `nxs` tool's host package ships the node's udev rule, which gives it the camera buses' group, `i2c`, with mode 0660.
- `/dev/nxs-door` runs a window at an NXS Pod's main door while its camera door serves no camera personality. The same holds where the camera door's read fails after the header. The window uses the header's `STAGED` cell and row capacity. A request at the camera door itself still answers the read's errno, `ENOENT` for no personality.
- After a window another committer ran at its door ends READY, `nxs-csi2-tegra` reads the door's rows again. Each core control that moved reads the value in effect and raises its value event. A window at the NXS Pod's main door raises none. A window at an epoch the driver did not read the door at reads no row. The next session reads the door again. The framework's gain, exposure and frame rate stay the capture stack's, and the driver writes none of them.
- `nxs-csi2-tegra` offers `Gain In Effect`, id `NXS_CSI2_CID_BASE` plus 6 (`0x00982906`), a read-only control of the core on the node's sub-device. It holds the gain the last read of the rows or the driver's last commit left, in mdB. A commit between a session's `set_mode` and its stream start reaches the control at the next read of the rows. Its range is the gain row's minimum and maximum with a step of 1, so a value off the row's step reads as it is. It is not volatile, and each change raises its value event. A gain another committer committed reads there, while the framework's gain control keeps the capture stack's value.

### Changed
- `nxs-csi2-core` gates the camera map on its `RELEASE` cell, four bytes at `0x0026` naming the release as MAJOR, MINOR and PATCH, and its probe line names that release. The bytes at `0x0001` and `0x0019` are reserved and read 0.
- `nxs-csi2-core` stages a commit's rows and `MASK` in one write, reads the `RUN_MS` the map paints for that mask at `0x0010`, writes `COMMIT` alone and reads `STATE` once after the painted time; BUSY then is the device's failure. The map header carries `NXS_MAP_REG_RUN_MS` in place of the four per-kind bound cells.
- `nxs-csi2-core` reads a changed camera map again at a session's start on every host and re-points the row controls at the rows of their names. A read the host tool's bring-up tore at probe no longer stands until a reboot, and the Jetson adapter no longer asks for a module reload.
- The `nxs-csi2` door finds the graph's line-time row by its id, `NXS_PARAM_ID_LINE_TIME_NS` 10, and offers it as a read-only control. The map header carries the renumbered ids of release 1.3.
- The package carries the camera map header of NXS 1.3.0, and the NXS device behind a camera door is the pod: `nxs-csi2-core` reads the pod's identity and serial through the door and names the pod in its log lines.
- `nxs-csi2-core` waits a commit's painted bound and reads STATE once, instead of polling the door through the bound.
- `nxs-csi2-tegra` logs a pooled mode the camera map does not serve and keeps the session, instead of refusing it.
- A camera door that does not answer a commit's check is left alone for 500 ms before the next commit.
- The documentation names `nxs compose` for the boot entry and the per-port overlays the host tool writes.
- `nxs-csi2-core` commits only while a capture session is open on the link. A control set before that, tegracam's defaults at probe among them, waits in the held rows and lands at the session's start, so the host tool's bring-up of a port meets no commit of the driver's.
- `nxs-csi2-core` reads a camera door of the NXS Device Interface. The header is one latched read of 256 bytes, its region table names the `CELLS` and `DESCRIPTION` regions, and the description reads through the paged window between two reads of `DESCRIPTOR_EPOCH`. The rows, their `ROW_VALUES` lists in any record order and the mode table come from the description, and row indices are u16. The core takes `MAP_ID` 0xC4, `DOOR` 2 and a release of MAJOR 1 at any MINOR.
- `nxs-csi2-core` refuses an adapter that cannot read the 256 header bytes at once, with `EOPNOTSUPP`. A `DESC_PAGE` another host left on a later page is set to 0 before the read, and `DESC_PAGE` ends at 0 after an error as well.
- `nxs-csi2-core` commits without a mask. It reads `STATE` and `DESCRIPTOR_EPOCH` in one header read, then the rows' `STEP` cells. It writes the `STAGED` cells of the rows that take a value, reads `RUN_MS`, writes `COMMIT` 1 and reads `STATE` once after `RUN_MS`. A staging write or a `RUN_MS` read the bus cut ends with `COMMIT` 2. A `RUN_MS` of 0 ends with `COMMIT` 2 and `EPROTO`, and a moved epoch ends the commit with `ESTALE`.
- A row whose `STEP` cell reads 0 takes no value in the state in effect. Its control turns inactive, and a commit leaves the row out. The device's `STEP` replaces the drivers' own reading of the trigger for the rate and the exposure.
- The test pattern menu offers the first 256 codes of a longer list.
- A row's kind is APPLY, RUN or GATE. The trigger row commits as a RUN, and a row whose `KIND` reads 3 takes no control.
- The module version of `nxs-csi2-core` names the interface layout it reads and the release it was built from, `layout 1.3, release 1.3.0`.
- `nxs-csi2-core` probes a door once it serves a description and a personality, `DESC_SIZE` and `PERSONALITY_COUNT`, and takes the mode count from the `CAMERA_MAP` record. It reads the stream and the mode in the `LIVE` cells of the `STREAM` and `MODE` rows, since the header names no payload.
- A row's id is a family byte above an id within the family. The core knows the generic family's stream, mode and temperature and the camera family's ids. A row of another family is custom.
- The probe line counts the modes in the singular for one, `1 mode`, and `4 modes` for more.
- The core takes `DOOR` 2 as a driver door and names a device by its class: an NXS Pod, an NXS Camera or an NXS Module.
- `nxs-csi2-tegra` logs a device-tree mode of another camera of the port's pool, a rate within 0.1 fps of the camera map's top and a mode count that differs at info level. A rate past that tolerance warns.
- `nxs-csi2-map.h` names the `CELLS` region's arrays by index and lays out the `CAMERA_MAP` record, its head, law rows, mode table, bounds and part probe. It carries no address past the header, since the core reads every region's base from the region table. Its errno note names the six device values that differ from Linux's, `EBADMSG` among them.
- `nxs-csi2-map.h` says a driver door serves the serial alone of the `DEVICE` region. An NXS Pod's `RUN_MS` reads 9 ms with nothing staged, and its main door powers up READY.
- The package carries the door core with `nxs_csi2_core_init_locked()` and `nxs_csi2_core_reread_locked()`, which read and re-read the door under the controls' lock a caller holds. `nxs-csi2-tegra` calls the forms that take the lock.
- `nxs-csi2-map.h` names `PROBE` at `0x0031`, the verdict of the personality's probe, which the drivers do not read.
- `nxs_csi2_core_run_mode()` takes no park flag. A RUN leaves the gate as it finds it. `nxs-csi2-tegra` parks a streaming sensor, runs the mode and starts it again with a GATE 1.
- `nxs-csi2-core` reads a mode's depth from its CSI-2 data type code, `DATA_TYPE`. A mode whose code is not a RAW code of the map header has no media bus code: the core logs it with the code in hex and leaves it out. `nxs-csi2-map.h` has no depth byte: byte 4 of a mode row is reserved and reads 0, and the header names the data type codes with the bits of a sample and of a pixel.
- The driver's log lines and the documents name the NXS Pod and the NXS Hub by their full names.
- `nxs-csi2-map.h` names the camera family's `AUTO_EXPOSURE` and `AUTO_WHITE_BALANCE` rows, ids 269 and 270. The core offers a door's row of either id as a custom control by its name.
- `nxs-csi2-map.h` carries the NXS 1.3.0 notes on `RUN_MS` during a run, on `DESCRIPTOR_EPOCH` 0 during a load and on the MINOR a host reads. The core's own reads stay as this section states them.
- `nxs-csi2-core` reads a camera door of release MAJOR 1 at any MINOR and PATCH, as the `nxs` tool does. It skips a record of a type it does not know by the record's own length. A door of another MAJOR answers `ENODEV`, and the refusal names both releases.
- The package's version adds the build's Debian revision, `39.2.1+nxs1.3.0-1`, so dpkg orders it above the `39.2.1+nxs1.3.0` package built on 2026-11-16.
- `nxs-csi2-map.h` names a main door's `OUTPUTS` region, type 6, and the camera family's `TRIGGER_OFFSET_NS` row, id 271. The core's own reads stay as this section states them.

### Fixed
- `install.sh` keeps a per-port overlay the host tool wrote under the package's default name instead of replacing it with the package's own.
- A re-read of the door puts each row control back on a row of its id and shape, a custom row's on its name too. A row of another shape, a menu that would outgrow its values among them, takes a fresh control at the next bind.
- An enum row's inline values read as u16, unsigned in a signed row too, as the device and the host tool read them. A value of 0x8000 or above commits as the row lists it, never sign-extended.
- A re-read keeps a 32-bit range control off a row whose `MAX` now passes 2147483647. The row takes a 64-bit control at the next bind, so no value above that limit is clamped away.
- A read-only row that serves `ROW_UNREAD` has no reading yet. Its control reads inactive and keeps its value until the first reading, instead of reading -2147483648.
- Two `nxs-csi2-tegra` doors on one CSI port each create their own debugfs directory, named by bus and address, so the second no longer logs `Directory 'nxs-csi2_c' with parent '/' already present!`.
- A camera door whose map answers after the probe makes the core's controls at its first session, while its sub-device is open to sets. A set or a read that meets one of those controls before its row holds it sets nothing and keeps the value. The row controls turn active under the handler's lock.

## [39.2.1+nxs1.2.0] - 2026-10-19

### Added
- `nxs-csi2-core`, the NXS camera map's client, shared byte for byte with the public mainline driver: the map's transfers, the commit windows of the host interface, the rows and the mode table, and one V4L2 control for every row the capture stack does not drive itself. Its constants are generated from the map's one source, `nxs-csi2-map.h`.
- The camera map's controls on a pod's or a smart camera's video node: `Trigger Mode` (free run, fast trigger, sequential trigger, as the device offers them), `Test Pattern`, `Black Level`, `Temperature`, and one control per custom row of the device, named as the device names it.
- A passive camera node, `aliensense,passive`: the stream of a port whose hub another host owns reaches this host with no transfer on its control bus.
- `nxs-csi2-tegra` builds its frame-format table from the overlay's mode nodes and checks the camera map's mode table against them at the first session the map answers. A mode the map does not serve refuses the session with a line naming it.

### Changed
- `nxs_csi2_tegra` is `nxs-csi2-tegra`, the tegracam adapter over the shared core. It commits with the host interface's windows: the painted apply time first, then a `STATE` read every millisecond for 20 ms, and the painted run time before a mode switch or a trigger conversion. A control set while the map is INERT waits and commits at the next session that finds the map configured.
- The package's `Description` and its modules: `universal_aliensense.ko`, `nxs-csi2-core.ko`, `nxs-csi2-tegra.ko` and `aliensense_generic_des.ko`.

### Removed
- The four FRAMOS-named private controls `shutter_mode`, `test_pattern`, `operation_mode` and `black_level`. `Trigger Mode` replaces `shutter_mode`, the core's `Test Pattern` and `Black Level` replace the other two by the map's rows, and `operation_mode`, which committed nothing, has no successor.

## [39.2.1-1] - 2026-09-28

### Added
- The first package for Jetson Linux 39.2.1 (JetPack 7.2.1, kernel 6.8): the `universal_aliensense` sensor driver, steered by the control table the device tree carries, and the `aliensense_generic_des` deserializer driver.
- The three fixed overlays: the camera mux, `cam0-gmsl` and `cam1-gmsl`; the `nxs` host tool generates the per-port overlays.
- The package refuses a host running another Jetson Linux release or lacking its kernel, and ships its source under `/usr/src/nxs-jetson-<l4t>/`.

## [36.4.4-1] - 2026-09-28

### Added
- The first package for Jetson Linux 36.4.4 (JetPack 6.2.1, kernel 5.15): the `universal_aliensense` sensor driver, steered by the control table the device tree carries, and the `aliensense_generic_des` deserializer driver.
- The three fixed overlays: the camera mux, `cam0-gmsl` and `cam1-gmsl`; the `nxs` host tool generates the per-port overlays.
- The package refuses a host running another Jetson Linux release or lacking its kernel, and ships its source under `/usr/src/nxs-jetson-<l4t>/`.
