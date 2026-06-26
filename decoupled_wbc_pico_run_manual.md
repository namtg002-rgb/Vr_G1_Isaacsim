# Decoupled-WBC PICO → Isaac G1 Teleop 실행 매뉴얼

목표: Isaac Sim에서 Unitree G1을 띄우고, PICO HMD + 양손 controller로 상체 teleop을 한다.

현재 추천 기본값은 **150 Hz PhysX / 50 Hz policy**, 즉 physics 3 tick마다 WBC target 1번이다.

## 0. Isaac 준비

Isaac Sim에서 아래 USD를 연다.

```text
/home/namtg002/sonic_teleop/assets/g1_body_import.usd
```

아직 Play는 누르지 않는다.

## 1. Terminal A: Decoupled-WBC policy daemon

항상 먼저 켠다.

```bash
~/sonic_teleop/scripts/run_decoupled_policy_daemon.sh
```

정상 로그:

```text
[OK] Decoupled Balance RL daemon ready: IK=:5570 state=:5571 target=:5572
[MODE] waist_source=ik
```

## 2. Terminal B: PICO IK streamer 선택

PICO XRoboToolkit에서 `Send`를 켠다.  
캘리브레이션은 **A 버튼이 아니라 RIGHT TRIGGER** 를 0.4초 누른다.

### A안: head-waist OFF, wrist orientation OFF

가장 안정적인 진단 모드. 손 위치만 본다.

```bash
~/sonic_teleop/scripts/run_pico_decoupled_ik_streamer_position_only.sh
```

동작:

```text
손 위치     -> 팔 IK
손목 회전   -> 무시
머리/허리   -> 무시
하체        -> Balance policy
```

좌우 팔 mapping, 떨림, 기본 안정성을 확인할 때 쓴다.

### B안: head-waist OFF, wrist orientation ON

현재 가장 추천하는 일반 상체 teleop 모드.

```bash
~/sonic_teleop/scripts/run_pico_decoupled_ik_streamer_wrist_only.sh
```

동작:

```text
손 위치     -> 팔 IK
손목 회전   -> wrist/arm orientation IK
머리/허리   -> 무시
하체        -> Balance policy
```

머리 움직임 때문에 허리가 흔들리는 문제를 막고, 손목 회전만 추가하고 싶을 때 쓴다.

### C안: head-waist ON, wrist orientation ON

상체 전체 모드. HMD 회전을 G1 허리 yaw/roll/pitch reference로 보낸다.

```bash
~/sonic_teleop/scripts/run_pico_decoupled_ik_streamer.sh
```

동작:

```text
손 위치     -> 팔 IK
손목 회전   -> wrist/arm orientation IK
머리 회전   -> G1 waist yaw/roll/pitch reference
하체        -> Balance policy
```

허리까지 같이 움직이고 싶을 때 쓴다.  
다만 HMD 노이즈나 사용자 자세 변화가 허리 target으로 들어가므로, 팔 mapping 디버깅 중에는 쓰지 않는 편이 좋다.

## 3. PICO calibration

Terminal B가 아래처럼 기다리면:

```text
[WAIT] IK stream locked. Hold right-trigger in neutral pose to calibrate
```

PICO를 쓰고:

1. XRoboToolkit `Send ON`
2. G1과 같은 방향을 본다고 생각
3. 양손을 편한 neutral 자세에 둠
4. **RIGHT TRIGGER** 를 0.4초 hold

정상 로그:

```text
[OK] Decoupled-WBC calibration captured
[IK] sent=...
```

주의:

- A 버튼은 XRoboToolkit Send를 꺼버릴 수 있으니 쓰지 않는다.
- calibration 순간의 HMD/controller 자세가 이 세션의 기준 자세가 된다.

## 4. Isaac Script Editor: 한 줄만 실행

Isaac Script Editor에는 아래 한 줄만 넣는다.

```python
exec(compile(open("/home/namtg002/sonic_teleop/scripts/isaac_autorun_external_decoupled_wbc.py", encoding="utf-8").read(), "/home/namtg002/sonic_teleop/scripts/isaac_autorun_external_decoupled_wbc.py", "exec"))
```

정상 로그:

```text
[OK] External Decoupled-WBC AUTORUN is ready.
```

이 스크립트가 자동으로 하는 일:

```text
reset
150Hz/50Hz 설정
PD drive/friction/spawn 설정
external WBC shadow 시작
Play 이후 target_seen 대기
standing align
controller arm
gravity + PD enable
```

## 5. Isaac Play

Terminal A/B가 모두 정상이고, PICO calibration도 끝났으면 Isaac에서 Play를 한 번 누른다.

정상 최종 로그:

```text
[DECOUPLED_AUTORUN] ENABLED complete
[OK] Gravity enabled and Decoupled-WBC PD control ENABLED.
```

이제 teleop이 live 상태다.

## 6. 비상정지

Isaac Script Editor:

```python
exec(compile(open("/home/namtg002/sonic_teleop/scripts/isaac_emergency_freeze_decoupled_wbc.py", encoding="utf-8").read(), "/home/namtg002/sonic_teleop/scripts/isaac_emergency_freeze_decoupled_wbc.py", "exec"))
```

그리고 Terminal A/B는 `Ctrl+C`.

## 추천 사용 순서

처음 확인:

```text
Terminal A: run_decoupled_policy_daemon.sh
Terminal B: run_pico_decoupled_ik_streamer_position_only.sh
Isaac: autorun 한 줄
```

팔 위치 mapping이 맞으면:

```text
Terminal B: run_pico_decoupled_ik_streamer_wrist_only.sh
```

손목 회전까지 괜찮으면:

```text
Terminal B: run_pico_decoupled_ik_streamer.sh
```

즉:

```text
position only -> wrist only -> wrist + head-waist
```

순서로 기능을 하나씩 켠다.
