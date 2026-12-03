# Prepare local Personal Apps

Prepare each binary explicitly on a compatible Linux x86-64 build host. The legacy builds pin Rust and Cargo `1.99.1`, the Rust Android target `aarch64-linux-android`, and Android NDK `29.0.14206865`. Point `ANDROID_NDK_HOME` to that NDK and make the locked dependencies available in the local Cargo cache. From the repository root, set `HOST_SCRATCH_PARENT` to an existing directory outside any Git worktree and create a disposable build directory there.

```sh
source_root=$(pwd -P)
scratch=$(mktemp -d "${HOST_SCRATCH_PARENT:?}/control-apps.XXXXXXXX")
```

For Battery charge limit, run the existing builder. The output is `$scratch/battery-target/aarch64-linux-android/release/native-charge`. [Battery build provenance](../plugins/battery-charge-limit/native/README.md)

```sh
(
  set -eu
  cp -R "$source_root/plugins/battery-charge-limit/native" "$scratch/battery-native"
  CARGO_TARGET_DIR="$scratch/battery-target" sh "$scratch/battery-native/build-android.sh"
)
```

For CPU frequency control, copy the legacy native source to scratch and apply the Configure patch there. The output is `$scratch/cpu-target/aarch64-linux-android/release/cpu-control-native`. The patched executable has a new digest. Verify it against the SHA-256 printed by its own builder run. [CPU build provenance](../plugins/cpu-control/NOTICE.md)

```sh
(
  set -eu
  cp -R "$source_root/plugins/cpu-control/native" "$scratch/native"
  git -C "$scratch/native" apply "$source_root/personal-apps/cpu-control/configure.patch"
  CARGO_TARGET_DIR="$scratch/cpu-target" sh "$scratch/native/build-android.sh"
)
```

In Termux, work from the root of the disposable checkout currently selected in Control. Set `BATTERY_PAYLOAD` or `CPU_PAYLOAD` to the absolute path of the corresponding prepared binary accessible in Termux. Run `sha256sum` on that file and compare it with the builder's output before assembling the app. Run the block for the app you prepared. Each block checks the payload and destination, assembles the app under `.tmp/`, then moves it into place and indexes only its app files.

## Battery charge limit

```sh
(
  set -eu
  test -f "${BATTERY_PAYLOAD:?}"
  test -s "$BATTERY_PAYLOAD"
  test "$(wc -c < "$BATTERY_PAYLOAD")" -le 2097152
  test ! -e battery-charge-limit
  test ! -L battery-charge-limit
  mkdir -p .tmp
  stage=$(mktemp -d .tmp/prepare-battery.XXXXXXXX)
  cp personal-apps/battery-charge-limit/plugin.json "$stage/plugin.json"
  cp plugins/battery-charge-limit/hook.sh plugins/battery-charge-limit/thresholds.sh \
     plugins/battery-charge-limit/session.sh plugins/battery-charge-limit/input-suspend.sh \
     plugins/battery-charge-limit/NOTICE.md "$stage/"
  install -m 755 "$BATTERY_PAYLOAD" "$stage/native-charge"
  mv -nT -- "$stage" battery-charge-limit
  test ! -e "$stage"
  git add -- battery-charge-limit/plugin.json battery-charge-limit/hook.sh \
     battery-charge-limit/thresholds.sh battery-charge-limit/session.sh \
     battery-charge-limit/input-suspend.sh battery-charge-limit/NOTICE.md \
     battery-charge-limit/native-charge
)
```

## CPU frequency control

```sh
(
  set -eu
  test -f "${CPU_PAYLOAD:?}"
  test -s "$CPU_PAYLOAD"
  test "$(wc -c < "$CPU_PAYLOAD")" -le 2097152
  test ! -e cpu-control
  test ! -L cpu-control
  mkdir -p .tmp
  stage=$(mktemp -d .tmp/prepare-cpu.XXXXXXXX)
  cp personal-apps/cpu-control/plugin.json "$stage/plugin.json"
  install -m 755 "$CPU_PAYLOAD" "$stage/cpu-control-native"
  mv -nT -- "$stage" cpu-control
  test ! -e "$stage"
  git add -- cpu-control/plugin.json cpu-control/cpu-control-native
)
```

Run Preview in Control, then choose the app to open import review. Keep generated executables indexed locally for Preview and out of commits and pushes. Update requires a clean index and working tree.
