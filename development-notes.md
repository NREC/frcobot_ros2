# Development notes

Fork of [FAIR-INNOVATION/frcobot_ros2](https://github.com/FAIR-INNOVATION/frcobot_ros2).


## Branches

- `main`: read-only mirror of upstream `main`.
- `dev`: development branch, i.e. `main` with custom features and bug fixes. Upstream changes should be merged from
  `main`. Never rebase or force-push, since downstream workspaces can pin to specific commits.

```bash
git remote add upstream https://github.com/FAIR-INNOVATION/frcobot_ros2.git   # once per clone
git fetch upstream
git checkout main && git merge --ff-only upstream/main && git push origin main
git checkout dev && git merge main
```

New upstream hardware packages do not have a `COLCON_IGNORE`. After merging, exactly one `fairino_hardware*` package
must remain buildable:

```bash
for d in fairino_hardware*/; do [ -e "$d/COLCON_IGNORE" ] || echo "$d"; done   # must print one line
```


## Versioning

Three independent version numbers are used in upstream:

- Robot/controller software (`4.0.0`): return value of `GetSoftwareVersion()`. It is used to name the hardware packages
  (`fairino_hardware_v4_0_0`).
- C++ SDK (`2.4.0`): the vendored `libfairino.so.2.4.0`. Each SDK tag pairs it with a controller version
  (`v2.4.0-robot4.0.0`).
- ROS driver (`3.0.0`): the release of upstream's packages. It appears only in upstream commit messages.


## Hardware packages

Upstream ships one `fairino_hardware_vX_Y_Z` package per controller firmware, each vendoring the matching `libfairino`
SDK build. The ros2_control plugin source is identical in all of them. They all export the same plugin name
(`fairino_hardware/FairinoHardwareInterface`) and install `libfairino.so.2`. With several packages installed, pluginlib
silently loads the alphabetically first package, and `libfairino.so.2` resolves through `LD_LIBRARY_PATH`. So only the
selected version is built, and every other `fairino_hardware*` package has a `COLCON_IGNORE`.

The unversioned `fairino_hardware` package is upstream's runtime dispatcher for the service API (`ros2_cmd_server`),
and is unrelated to ros2_control.

The selected version must match the controller software on every robot using this workspace. To change it:

1. Upgrade the controller software on all robots to the new version.
2. Move the `COLCON_IGNORE` from the new package to the old one.
3. Port the old package's `dev` changes (`git diff main dev -- fairino_hardware_vOLD/`) to the new package.
4. Build the aarch64 `libfairino` for the new SDK version (see below) and add it to the new package.
5. In downstream workspaces, delete the old package's `build/` and `install/` directories. A stale install still
   registers the plugin.


## libfairino for aarch64

Upstream vendors only an x86_64 Linux build. Build the aarch64 library from
[fairino-cpp-sdk](https://github.com/FAIR-INNOVATION/fairino-cpp-sdk), at the tag that matches the vendored
`libfairino.so.2.A.B` (for example, `v2.4.0-robot4.0.0`). Build natively on an aarch64 machine or in a container
running the target's Ubuntu release, so glibc matches. Add it in `libfairino/lib/aarch64/` of the selected package,
next to upstream's x86_64 build in `libfairino/lib/`:

```bash
git clone --depth 1 --branch v2.A.B-robotX.Y.Z https://github.com/FAIR-INNOVATION/fairino-cpp-sdk.git
cmake -S fairino-cpp-sdk/libfairino -B build
cmake --build build --target fairino -j"$(nproc)"   # -> fairino-cpp-sdk/libfairino/LinuxBuild/bin/libfairino.so.2.A.B
```

The Python SDK's `Robot.c` is the Cython-generated source for the Python module, and does not correspond to this
library.

### Checking the build

Compare the aarch64 build with upstream's x86_64 build. Run the metadata commands on both `aarch64/$lib` and `$lib`:

```bash
cd fairino_hardware_vX_Y_Z/libfairino/lib && lib=libfairino.so.2.A.B
file -b aarch64/$lib                                           # type, architecture, build ID, debug info
objdump -p aarch64/$lib | grep -E 'SONAME|NEEDED'              # SONAME must be libfairino.so.2
readelf -p .comment aarch64/$lib                               # compiler
for v in GLIBC GLIBCXX CXXABI; do                              # minimum runtime, must be available on the target
  objdump -T aarch64/$lib | grep -oE "${v}_[0-9.]+" | sort -uV | tail -1
done
nm -DC --defined-only aarch64/$lib | grep -c ' T FRRobot::'    # number of exported FRRobot methods
```

Both builds must export the same `FRRobot` API, and the aarch64 build must export every method declared in `robot.h`.
Both commands print nothing on success (`cut` drops `nm`'s address column, which differs between builds):

```bash
diff <(nm -DC --defined-only $lib | grep ' T FRRobot::' | cut -d' ' -f3- | sort -u) \
     <(nm -DC --defined-only aarch64/$lib | grep ' T FRRobot::' | cut -d' ' -f3- | sort -u)
comm -23 <(grep -oE '^\s*errno_t\s+\w+\(' ../include/robot.h | grep -oE '\w+\($' | tr -d '(' | sort -u) \
         <(nm -DC --defined-only aarch64/$lib | grep -oE ' T FRRobot::\w+' | cut -d: -f3 | sort -u)
```


## dev changes

- `COLCON_IGNORE` in every `fairino_hardware*` package except the selected version, and in the `*_moveit2_config`
  packages.
- aarch64 SDK in the selected package (`libfairino/lib/aarch64/`), chosen in its `CMakeLists.txt` by
  `CMAKE_SYSTEM_PROCESSOR`.
- `fairino_description/urdf/` is identical to `main`. Corrected copies are in `fairino_description/urdf_corrected/`:
  `<inertial>` origins in the link frames (upstream uses the child-joint frames), `*_link` link names, the `<origins>`
  tag in `fairino5_v6`, and `safety_controller` soft limits equal to the hard limits in `fairino10_v6`, `fairino16_v6`
  and `fairino20_v6`.
- This file.


## Upstream limitations (checked at v4.0.0)

- The plugin exports only `position` command and state interfaces; velocity and effort are commented out. `on_init`
  rejects joints whose first command interface is not `position`.
- The SDK provides joint speeds and torques (`GetActualJointSpeedsDegree`, `GetJointTorques`, or
  `actual_qd`/`jt_cur_tor` in `ROBOT_STATE_PKG`) and a torque servo (`ServoJT`), but no joint-velocity servo.


## To do

- [ ] Delete `hotfix/support-aarch64` once `dev` has been tested with downstream.
- [ ] Make the `safety_controller` gains (`k_position`, `k_velocity`) consistent in `urdf_corrected/`: 15/10 in most
  URDFs, 100/40 in `fairino10_v6`/`fairino16_v6`/`fairino20_v6`, the effort/velocity limits in `fr3c`/`fr5c`, 0/0 in
  `fr3mt`, and none in `FR5WML`. Note: This is not an issue for position control since MoveIt and the position
  controllers do not use them.
