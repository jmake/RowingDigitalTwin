# Simulation Instructions

## 1. General

- **1.a** Answers are concrete, to the point, free of redundancy and in English.
- **1.b** The AI does what the user says, when the user says it and how the user says it.
- **1.c** A question gets an explicit answer to that question, and nothing else.

## 2. Simulations

- **2.a** Maximum two changes per experiment.
- **2.b** Every change must be authorized by the user.

## 3. Model

Values of `rower-mujoco-2d_u4_finish.html`. Planar side view; both arms and both legs combined; MuJoCo 4.2.0; gravity 9.81 m/s².

### 3.a Body

**Segments** (body mass 75 kg, assumed; mass shares and centers of mass based on de Leva 1996)

| Segment | Length (cm) | Mass (kg) | Center of mass |
|---|---|---|---|
| Trunk and head | 49.4 | 37.80 | 57 % from hip |
| Upper arms | 27.3 | 4.07 | 58 % from shoulder |
| Forearms and hands (to handle) | 34.5 | 3.35 (+0.60 handle) | 78 % from elbow |
| Thighs | 40.1 | 21.24 | 59 % from knee |
| Shins | 41.9 | 6.50 | 56 % from ankle |
| Feet (ankle to toe joint) | 10.4 | 2.06 | 50 % |

- Rotational inertia of each segment: mass × (0.3 × length)² + 0.005 kg·m².
- Chain of joints: toes, ankle, knee, hip, shoulder, elbow. Toes fixed to the footplate.

**Joint torque limits, both sides together** (N·m, at zero speed)

| Joint | One direction | Other direction | Source |
|---|---|---|---|
| Hip | Extension 426 (at best angle) | Flexion 299 (at best angle) | Anderson 2007 |
| Knee | Extension 432 (at best angle) | Flexion 230 (at best angle) | Anderson 2007 |
| Ankle | Plantar flexion 252 (at best angle) | Dorsiflexion 87 (at best angle) | Anderson 2007 |
| Shoulder | Extension 174 | Flexion 161 | Lategan |
| Elbow | Extension 100 | Flexion 117 | Lategan |
| Toes | 0 (free) | 0 (free) | Damping 3 N·m·s/rad (assumed) |

- Hip, knee and ankle torque changes with angle and speed; strength based on 75 kg and 1.80 m (assumed).
- Shoulder and elbow change with speed only (assumed, same shape as hip extension).

**Motion**

| Parameter | Value |
|---|---|
| Joint motors | Position control: stiffness 4000, damping 300 |
| Fastest target change | 360°/s (assumed) |
| Ankle flexion limit | 24° (assumed) |
| Knee, start to end | 47° to 178°, during 0-60 % of the drive |
| Trunk, start to end | 60° to 135°, during 25-75 % |
| Shoulder, start to end | 79° to -44°, during 35-75 % |
| Elbow, start to end | 161° to 60°, during 35-75 % |
| Drive / recovery | 0.85 s / 1.47 s |
| Control interval | 0.02 s |

Trained models change these motions within their learned ranges.


**Contacts and geometry**

| Parameter | Value |
|---|---|
| Seat | 1.5 kg (assumed), ball of radius 10 cm, rests on the rail without friction |
| Rail | 145 cm long, 36 cm high; a second bar above holds the seat down |
| Hip height | 46 cm |
| Footplate | 45°, 30 cm long |
| Heel | Contact ball of radius 3 cm; the heel can lift |
| Handle | 0.6 kg (assumed), radius 1.65 cm |
| Body half depth (trunk / thigh / shin) | 12.5 / 8 / 5.5 cm (assumed); used for handle penetration, not as collisions |

### 3.b Flywheel, chain and return cord

| Parameter | Value |
|---|---|
| Flywheel inertia I | 0.1001 kg·m² |
| Sprocket radius r | 1.427 cm (14 teeth, 1/4 inch chain) |
| Equivalent mass at the handle (I / r²) | about 492 kg |
| Drag factor | 130 (k = 130 × 10⁻⁶ N·m·s²); adjustable 70-230 |
| Chain stiffness | 20,000 N/m (assumed) |
| Chain damping | 300 N·s/m (assumed) |
| Chain exit | 0.81 m forward, 0.60 m high (estimated from a photo) |
| Return cord | 12 N at the catch to 20 N at 1.3 m |
| Time step | 0.002 s |

**Equations**

| Quantity | Equation |
|---|---|
| Chain force | F = max(0, stiffness × stretch + damping × slip), only when stretched |
| Flywheel speed | I · dω/dt = F · r − k · ω² |
| Handle force | F + return cord |
| Clutch | The chain drives the flywheel on the pull; the flywheel spins freely on the recovery |

### 3.c Model built into the page

Work and peak: values shown by the finish version. Real rower: work 820 J, peak 1027 N.

| Model | Test | Training | Timing | Training error (N) | Work (J) | Peak (N) |
|---|---|---|---|---|---|---|
| Smooth curve, return cord | 18, run 2 | Weak smooth-motion penalty (0) + stronger late-force penalty | New | 108 | 701 | 919 |

- Timing "New": knee 0-60 %, trunk 25-75 %, arms 35-75 %.

## 4. Tests

**Definitions**

| Term | Meaning |
|---|---|
| Error | RMS difference between the simulated and real force-travel curves (N). Lower is better. |
| F1.2 | Force at 1.2 m of handle travel (N) |
| Real rower | Černe 2013, E5: peak 1027 N, work 820 J, travel 1.33 m, F1.2 255 N |
| PPO / CEM | Training methods (Proximal Policy Optimization / Cross-Entropy Method) |
| Seed | Random starting number; a second seed repeats a test |

### 4.a Pose detection (early versions)

| # | Test | Result |
|---|---|---|
| 1 | 2, 3 and 4 cameras: leg / arm position error | 2: 5.4 / 10.7 cm. 3: 3.5 / 4.8 cm. 4: 3.4 / 4.1 cm |
| 2 | Processing speed options (frames per second) | Original 0.85, no copy 0.85, limit 5 1.52, alternate 1.56, video mode 1.45, low resolution 0.92, worker 3.55, detection off 7.23 |

### 4.b Reference fit and model changes

| # | Test | Result |
|---|---|---|
| 3 | Fit of leg, trunk and arm timing to a measured force curve | Drive 0.748 s; legs 0-66 %, trunk 9-86 %, arms 37-100 % |
| 4 | Removing model changes one at a time (speed limit, seat rollers, seat contact, pose, chain exit) | Result not recorded |

### 4.c Training, main model

Time step 0.002 s, chain 20,000 N/m, chain exit 0.86 / 0.57 m, no return cord. Error uses chain force.

| # | Test | Error, seed 1 / seed 2 |
|---|---|---|
| 5 | CEM, one pull | 374 |
| 6 | PPO, work reward only | 322 |
| 7 | PPO, learned timing | 254 |
| 8 | PPO, curve reward | 158 / 163 (seed 3: 226) |
| 9 | PPO, learned timing + curve reward | 145 |

Tests 10-15 include the curve reward.

| # | Test | Error, seed 1 / seed 2 |
|---|---|---|
| 10 | Standard PPO fixes (initialization, input scaling, learning-rate decay) | 159 / 167 |
| 11 | Free joint targets | 121 / 118 |
| 12 | Varied starting points | 174 / 173 |
| 13 | Tests 10 + 11 + 12 together | 150 / 175 |
| 14 | Test 11, continued with: hands below shoulders, minimum pull length, more curve weight late in the pull | 111 / 112 |
| 15 | Test 14 + arms finished by the end of the pull | 123 / 115 |

### 4.d Training, finish version

Time step 0.002 s, new arm timing (35-75 % of the drive), close finish. Tests 17-18 add the return cord and chain exit 0.81 / 0.60 m.

| # | Test | Error, run 1 / run 2 | F1.2, run 1 / run 2 | Outcome |
|---|---|---|---|---|
| 16 | Penalty for force below the real curve late in the pull | 147 / 136 | 280 / 271 | Run 2 saved as "Close finish, longer force" |
| 17 | Smooth-motion penalty, strong (20 and 8) | 120 / 108 | 36 / 44 | Rejected: force drops at the end |
| 18 | Smooth-motion penalty, weak (3 and 0) + stronger late-force penalty | 109 / 108 | 243 / 240 | Run 2 saved as "Smooth curve, return cord" |

### 4.e Geometry and physics checks

| # | Test | Result |
|---|---|---|
| 19 | Earlier arm timing (to stop the force drop) | Changed from 55-100 % to 35-75 % of the drive |
| 20 | Finish position of the hands | Shoulder -44°, elbow 60° |
| 21 | Chain exit measured on a Concept2 side photo | 0.81 m, 0.60 m high. Rough estimate: the two photo scales differ by 22 % |
| 22 | Return cord force from published hand-scale readings | 12 N at the catch to 20 N at 1.3 m |
| 23 | Faster stroke timing so the pull ends within the drive | Did not fix the flywheel test |
| 24 | Flywheel code tested alone | Pass: drag law (0.016 %), no speed-up without pull, no second pull, energy (0.06 %). Fail: handle following (49.7 % error; 3.5 % with a much stiffer chain) |
| 25 | Chain stiffness from the Tsubaki RS25 catalog graph | About 250,000 N/m for 1 m (read by eye, ±10 %) |
| 26 | Error at 20,000 / 40,000 / 80,000 N/m, time step 0.002 s | 108 / 162 / 269. **Invalid:** mostly a time-step error |
| 27 | Time-step convergence, 250,000 N/m, untrained motion | Work 397 J at 0.002 s; 995-1028 J at 0.000125 s and below |
| 28 | Alternative chain damping method | Wrong results; discarded |

### 4.f Stiff chain version

Chain 250,000 N/m, damping 1060 N·s/m (assumed), time step 0.000125 s.

| # | Test | Result |
|---|---|---|
| 29 | Flywheel test corrected (measured after the pull ends) | 11 of 11 page tests pass (before: 10 of 11) |
| 30 | "Smooth curve, return cord" model, no retraining | Error 134, F1.2 144, peak 855 N, work 695 J |
| 31 | Retraining at 0.00025 s, evaluated at 0.000125 s | Error 134 / 135, F1.2 143 / 93. No improvement; training and evaluation time steps differed |

### 4.g Finish version test fix

| # | Test | Result |
|---|---|---|
| 32 | Corrected flywheel test from the stiff version, applied to the finish version (test code only; no physics change) | 11 of 11 page tests pass (before: 10 of 11). Handle following is not checked (see test 24) |

### 4.h Models removed from the page

Work and peak as shown before removal. Timing "Old": knee 0-65 %, trunk 30-80 %, arms 55-100 %.

| Model | Test | Training | Timing | Training error (N) | Work (J) | Peak (N) |
|---|---|---|---|---|---|---|
| Close finish, longer force | 16, run 2 | Penalty for force below the real curve late in the pull | New | 136 | 698 | 926 |
| Full pull, arms low | 15, seed 2 | Test 14 + arms finished by the end of the pull | Old | 115 | 705 | 988 |
| Free joints, arms low | 14, seed 2 | Free joint targets + hands below shoulders, minimum pull length, more late curve weight | Old | 112 | 709 | 975 |
| Curve reward (B) | 8, seed 1 | PPO with curve reward | Old | 158 | 671 | 865 |
| Standard PPO fixes | 10, seed 1 | Initialization, input scaling, learning-rate decay | Old | 159 | 678 | 826 |
| Free joint targets | 11, seed 2 | Free joint targets | Old | 118 | 708 | 964 |
| Varied starting points | 12, seed 2 | Varied starting points | Old | 173 | 669 | 821 |
| All three combined | 13, seed 1 | Tests 10 + 11 + 12 | Old | 150 | 705 | 926 |
