# Working checkpoint: Decoupled WBC lower balance + PICO Manager GMR upper17

Date: 2026-07-08  
Status: **standing works**. Lower Decoupled WBC finally stands after runtime drive fix; PICO Manager + GMR upper17 can be attached on top.

This document is a recovery/runbook checkpoint.  Use it before starting new GMR/IK/waist experiments.

## What is preserved

The current working USD was copied to:

```text
/home/namtg002/sonic_teleop/assets/g1_body_import_working_decoupled_wbc_gmr_upper17_20260708.usd
```

The key scripts were snapshotted here:

```text
/home/namtg002/sonic_teleop/checkpoints/working_decoupled_wbc_gmr_upper17_20260708/
```

Snapshot contents:

```text
run_decoupled_policy_daemon.sh
run_pico_manager_gmr_upper17_to_decoupled_ik_uncapped.sh
isaac_autorun_external_decoupled_wbc.py
isaac_start_decoupled_wbc_controller.py
pico_manager_gmr_upper17_bridge.py
decoupled_wbc_policy_daemon.py
previous_live_readme.md
```

The live files are still the ones under:

```text
/home/namtg002/sonic_teleop/scripts/
```

The checkpoint copies are for recovery/diffing only.

## What finally fixed standing

The main blocker was not the RL policy itself.  The Isaac runtime drive search path was wrong.

`SingleArticulation` was attached around:

```text
/World/g1_29dof_with_hand/pelvis
```

but the actual USD joint prims live under the articulation container:

```text
/World/g1_29dof_with_hand
```

Before the fix, runtime drive gains were effectively not applied to the 29 body joints:

```text
runtime drive gains configured for 0/29 joints
```

After the fix, the correct log is:

```text
runtime drive gains configured for 29/29 joints (not saved to USD)
runtime_drives=True
```

Without `29/29`, the RL target may appear on ZMQ, but Isaac joints do not have the correct runtime stiffness/damping/maxForce, so the robot behaves like the lower policy is not really active.

## Current architecture

```text
PICO manager :5566 pose(raw_body_poses)
  -> GMR xrobot->unitree_g1 waist+arms
  -> full 29DoF decoupled_ik_target :5570
  -> Decoupled WBC Balance RL daemon
       - current runner defaults waist ownership to policy
       - legs + waist come from policy/lower-body target
       - arms come from GMR target
  -> final 29DoF decoupled_wbc_target :5572
  -> Isaac External Decoupled-WBC controller
       - runtime drive gains configured for 29/29 body joints
       - lower/waist/arms applied as position targets with runtime drives
```

Important current choice:

```text
waist_source=policy
waist_location=lower_body
```

This means GMR can still publish waist values, but the policy daemon overwrites the waist from the Decoupled lower-body/policy side.  This is more stable than allowing PICO/GMR to steal waist authority while the legs are balancing.

## Terminal A: lower Decoupled WBC daemon

```bash
source /home/namtg002/miniconda3/etc/profile.d/conda.sh
conda activate sonic_teleop

cd /home/namtg002/sonic_teleop
./scripts/run_decoupled_policy_daemon.sh
```

Expected:

```text
[OK] DECOUPLED_GROOT=/home/namtg002/workspace_robotics/GR00T-WholeBodyControl_decoupled_clean
[OK] Decoupled Balance RL daemon ready: IK=:5570 state=:5571 target=:5572
[MODE] waist_source=policy waist_location=lower_body
```

If no arguments are passed, `run_decoupled_policy_daemon.sh` intentionally sets:

```bash
--waist-source policy --waist-location lower_body
```

## Isaac Script Editor

Open the working USD:

```text
/home/namtg002/sonic_teleop/assets/g1_body_import.usd
```

If the live USD gets broken, restore from the checkpoint:

```bash
cp /home/namtg002/sonic_teleop/assets/g1_body_import_working_decoupled_wbc_gmr_upper17_20260708.usd \
   /home/namtg002/sonic_teleop/assets/g1_body_import.usd
```

Run this in Isaac Script Editor:

```python
exec(compile(open("/home/namtg002/sonic_teleop/scripts/isaac_autorun_external_decoupled_wbc.py", encoding="utf-8").read(), "/home/namtg002/sonic_teleop/scripts/isaac_autorun_external_decoupled_wbc.py", "exec"))
```

Then press Isaac Play once.

Critical expected logs:

```text
[OK] External Decoupled WBC shadow armed
[DECOUPLED_PD] runtime drive gains configured for 29/29 joints (not saved to USD)
[DECOUPLED_PD] ... enabled=True ... fresh_target=True ... runtime_drives=True ... command_apply=True
```

If it says `0/29`, stop immediately; the standing fix is not active.

## Terminal M: PICO manager

```bash
source /home/namtg002/miniconda3/etc/profile.d/conda.sh
conda activate sonic_teleop

cd /home/namtg002/workspace_robotics/GR00T-WholeBodyControl_fresh
export PYTHONPATH=/home/namtg002/workspace_robotics/GR00T-WholeBodyControl_fresh:$PYTHONPATH

python gear_sonic/scripts/pico_manager_thread_server.py \
  --manager \
  --port 5566 \
  --vis_vr3pt \
  --vis_smpl \
  --auto_start_pose
```

Expected:

```text
[Manager] ZMQ socket bound to port 5566
[Manager] StreamMode switch: OFF -> POSE
[PoseLoop] FPS: ...
[PicoReader] ... fps: ...
```

## Terminal G: GMR upper to Decoupled IK

Use this script for the Decoupled WBC path:

```bash
source /home/namtg002/miniconda3/etc/profile.d/conda.sh
conda activate gmr

cd /home/namtg002/sonic_teleop
./scripts/run_pico_manager_gmr_upper17_to_decoupled_ik_uncapped.sh
```

This runner publishes to:

```text
tcp://127.0.0.1:5570 topic=decoupled_ik_target
```

Current settings:

```text
hz=15
cutoff_hz=6.0
max_step_rad=0.0
arm_scale=1.0
waist_scale=1.0
max_upper_from_default=0.0
```

Calibration:

1. Hold neutral PICO/GMR posture.
2. Hold the right trigger.
3. Wait for:

```text
[OK] GMR neutral captured
[GMR_UPPER17_LIVE] sent=... upper_peak=... waist=[...]
```

## Terminal D: optional monitor

```bash
source /home/namtg002/miniconda3/etc/profile.d/conda.sh
conda activate sonic_teleop

cd /home/namtg002/sonic_teleop
python scripts/monitor_decoupled_upper_targets.py
```

Expected after Terminal G is calibrated:

```text
IK seen=True ... source=pico_manager_gmr_upper17_bridge ... arm_delta=...
WBC seen=True ... ik_source=pico_manager_gmr_upper17_bridge ... arm_delta=...
```

If GMR is not attached yet, the monitor may show:

```text
ik_source=internal_default_upper_hold
arm_delta=0.000
```

That only means the lower balance daemon is using fallback upper targets.

## Do not use these for this checkpoint

Do not run this upper-only Isaac prep in the hybrid WBC setup:

```text
isaac_prepare_manager_gmr_upper17.py
```

It bypasses the lower Decoupled WBC path.

Do not use this upper-only bridge for Decoupled WBC:

```text
run_pico_manager_gmr_upper17_bridge.sh
```

It publishes to the old upper-only target topic, not to `:5570 decoupled_ik_target`.

## Frequencies

```text
Isaac physics:                    200 Hz
Isaac state bridge to RL daemon:   50 Hz
Decoupled RL inference:            up to 50 Hz, one per Isaac state tick
GMR upper source:                  15 Hz
Final Isaac command application:   50 Hz
```

## Known remaining issues

1. Waist ownership:

   The current stable runner gives waist authority to the policy.  This stabilizes standing but weakens waist teleop.  Future experiments should test:

   ```text
   waist_target = policy_waist + alpha * GMR_waist_delta
   ```

   Start with `alpha=0.2~0.3`.

2. Upper jitter:

   PICO/SMPL already has filtering, and the GMR runner uses `cutoff_hz=6.0`.  If upper-body tremor remains, add/adjust a joint-space LPF after GMR and before publishing `decoupled_ik_target`.

3. Fingers:

   The main controller currently stabilizes the 29 body DoFs.  The imported G1 articulation has 43 DoFs, so 14 hand/finger DoFs may need a separate runtime hold/drive if they shake during dynamics.

## Recovery checklist

If things get weird again:

1. Kill old processes.
2. Restore the checkpoint USD if needed.
3. Start Terminal A.
4. Run Isaac autorun.
5. Confirm `29/29`.
6. Confirm robot stands with fallback upper hold.
7. Only then start Terminal M and Terminal G.

The magic log is:

```text
runtime drive gains configured for 29/29 joints
runtime_drives=True
```

