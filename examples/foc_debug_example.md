# FOC 代码调试案例集

以下案例均来自真实 FOC 代码调试场景，展示了常见错误的识别方法和修复方案。

---

## 案例 1: Park 变换 sin 符号错误导致电机反转+抖动

### 用户代码（有 Bug）

```c
/* Park 变换: Iαβ → Idq */
Id = I_alpha * cos_theta + I_beta * sin_theta;
Iq = I_alpha * sin_theta - I_beta * cos_theta;  // ← 符号错误
```

### 问题分析

标准 Park 变换公式：
```
Id =  Iα * cos(θ) + Iβ * sin(θ)
Iq = −Iα * sin(θ) + Iβ * cos(θ)
```

用户的 Iq 计算：
```
Iq = Iα * sin(θ) − Iβ * cos(θ)
   = −( −Iα * sin(θ) + Iβ * cos(θ) )
   = −Iq_correct
```

结果：**Iq 符号取反** — 正转指令产生反向力矩，电流环试图追负目标产生抖动。

### 修复

```c
/* 正确的 Park 变换 */
Id = I_alpha * cos_theta + I_beta * sin_theta;
Iq = -I_alpha * sin_theta + I_beta * cos_theta;  // 注意 I_alpha 前是负号
```

**调试验证方法：** 手动旋转电机，Idq 应近似为直流值（Iq>0 对应正转），而非剧烈波动。

---

## 案例 2: Clarke 变换系数混淆 (等幅值 vs 等功率)

### 用户代码（有 Bug）

```c
/* 用户声称用的是等幅值变换，但系数用了 √(2/3) */
#define CLARKE_GAIN  0.81649658f   /* √(2/3) — 这是等功率变换的系数! */

I_alpha = Ia;
I_beta = (Ia + 2.0f * Ib) * CLARKE_GAIN;  /* 系数混用 */
```

### 问题分析

- 等幅值变换：`Iα=Ia, Iβ=(Ia+2Ib)/√3`，无额外系数（除 1/√3 外）
- 等功率变换：`Iα=√(2/3)*Ia, Iβ=√(2/3)*(Ia/2+Ib*√3/2)` 或 `Iβ=(Ib−Ic)/√2`
- 用户把两种变换的系数混在一起用了，导致电流幅值偏差约 18%

### 修复 — 方案 A (等幅值，推荐)

```c
/* 等幅值 Clarke — 简单，相电流峰值 = 矢量幅值 */
I_alpha = Ia;
I_beta = ONE_OVER_SQRT3 * (Ia + 2.0f * Ib);
/* 其中 ONE_OVER_SQRT3 = 0.577350269f = 1/√3 */
```

### 修复 — 方案 B (等功率)

```c
/* 等功率 Clarke — 功率计算方便，P = Vd*Id + Vq*Iq */
#define SQRT_2_3  0.81649658f
I_alpha = SQRT_2_3 * Ia;
I_beta = SQRT_2_3 * ONE_OVER_SQRT2 * (Ib - Ic);  /* = (Ib-Ic)/√2 */
```

**关键规则：** Clarke 和反 Clarke 必须使用相同约定的系数；如果 Clarke 用了 2/3，那电压输出也要对应处理。整个控制链系数不一致会导致扭矩常数标定错误。

---

## 案例 3: 积分项漏乘 Ts 导致 PID 不稳定

### 用户代码（有 Bug）

```c
typedef struct {
    float Kp, Ki, Kd;
    float integral;
    float prev_error;
    float out_max, out_min;
} PID_t;

float pid_update(PID_t *pid, float setpoint, float measurement)
{
    float error = setpoint - measurement;
    pid->integral += pid->Ki * error;          // ← 缺少 * Ts !
    pid->integral = CLAMP(pid->integral, pid->out_min, pid->out_max);

    float output = pid->Kp * error + pid->integral;
    return CLAMP(output, pid->out_min, pid->out_max);
}
```

### 问题分析

离散 PID 的标准形式：
```
integral[n] = integral[n-1] + Ki * error * Ts
```

用户遗漏了 `* Ts`。后果：
- 当 Ts=0.0001 (10kHz) 时，积分实际增益比预期大 10000 倍
- 用户为了补偿，把 Ki 设得非常小（如 0.0001），但换一个控制频率后必须重新调
- 不同控制频率下行为不同，代码不可移植

### 修复

```c
float pid_update(PID_t *pid, float setpoint, float measurement, float Ts)
{
    float error = setpoint - measurement;

    /* 抗积分饱和 (clamping integrator with back-calculation) */
    float output_p = pid->Kp * error;
    float output_i = pid->integral + pid->Ki * error * Ts;
    float output_unclamped = output_p + output_i;

    if (output_unclamped > pid->out_max) {
        output_i = pid->out_max - output_p;
    } else if (output_unclamped < pid->out_min) {
        output_i = pid->out_min - output_p;
    }

    pid->integral = CLAMP(output_i, pid->out_min, pid->out_max);
    return CLAMP(output_p + pid->integral, pid->out_min, pid->out_max);
}
```

**改进点：** 使用 clamping integrator (back-calculation) 代替简单的积分限幅，避免 windup。

---

## 案例 4: 电角度缺少极对数转换

### 用户代码（有 Bug）

```c
/* 从ABZ编码器读角度 */
encoder_count = TIM2->CNT;
float mech_angle = (float)encoder_count / ENCODER_CPR * 2.0f * PI;
float elec_angle = mech_angle;  // ← 缺少 * pole_pairs !
/* 直接用机械角度做 Park 变换 */
park_transform(I_alpha, I_beta, mech_angle, &Id, &Iq);
```

### 问题分析

- 电机有 N 对极（如 4 对极 = 8 极电机）
- 机械转一圈（360°），电气角转了 4 * 360° = 1440°
- 用机械角做 Park 变换：FOC 认为电机只有 1 对极，每转一圈只有一组正弦波，但实际上是 4 组
- 结果：电机根本不能正常旋转，电流环完全不跟踪

### 修复

```c
#define MOTOR_POLE_PAIRS  4

float mech_angle = (float)encoder_count / ENCODER_CPR * 2.0f * PI;
float elec_angle = mech_angle * MOTOR_POLE_PAIRS;

/* 归一化到 [0, 2π) */
while (elec_angle >= 2.0f * PI) elec_angle -= 2.0f * PI;
while (elec_angle < 0)          elec_angle += 2.0f * PI;

park_transform(I_alpha, I_beta, elec_angle, &Id, &Iq);
```

---

## 案例 5: SVPWM 扇区判断条件边界问题

### 用户代码（有 Bug）

```c
uint8_t svpwm_sector(float V_alpha, float V_beta)
{
    uint8_t sector = 0;
    if (V_beta > 0)                    sector |= 1;  // A
    if (SQRT3*V_alpha - V_beta > 0)    sector |= 2;  // B
    if (-SQRT3*V_alpha - V_beta >= 0)  sector |= 4;  // C  ← 混用 >= 和 >
    return sector;
}
```

### 问题分析

- A 和 B 条件用 `> 0`，C 条件用 `>= 0`
- 这导致在边界上 (Vβ=0 且 −√3*Vα−Vβ=0，即 Vα=Vβ=0) sector 可以同时满足多个条件
- 当 Vα=Vβ=0 时：A=0, B=0, C=1 → sector=4，而正常应该 sector=0 或做特殊处理
- 更严重的是，`>` 和 `>=` 不一致导致扇区切换时在边界附近可能跳过某个扇区

### 修复

```c
uint8_t svpwm_sector(float V_alpha, float V_beta)
{
    /* 统一用 > 0 判断 */
    uint8_t A = (V_beta > 0.0f) ? 1 : 0;
    uint8_t B = (SQRT3 * V_alpha - V_beta > 0.0f) ? 1 : 0;
    uint8_t C = (-SQRT3 * V_alpha - V_beta > 0.0f) ? 1 : 0;
    uint8_t sector = A + 2*B + 4*C;

    /* sector=0 或 sector=7 时 Vα=Vβ≈0，返回默认扇区 */
    if (sector == 0 || sector == 7) {
        return 1;  /* 或者保持上一周期的扇区值 */
    }
    return sector;
}
```

---

## 案例 6: 定点Q格式 PI 并行计算溢出

### 用户代码（有 Bug）

```c
/* Q15 格式的电流环 PI */
#define KP_Q15  8192    /* 0.25 in Q15 */
#define KI_Q15  164     /* 0.005 in Q15 */

int16_t current_pi(int16_t ref_q15, int16_t meas_q15)
{
    static int32_t integral_q30 = 0;  /* 声明是 Q30 */

    int16_t error_q15 = ref_q15 - meas_q15;
    integral_q30 += (int32_t)KI_Q15 * error_q15;  // Q15 * Q15 = Q30，不右移

    int32_t output_q30 = (int32_t)KP_Q15 * error_q15 + integral_q30;
    // Q15*Q15 = Q30, + Q30 = Q30

    /* 限幅 Q30 → 对应 ±0.95 Vbus/Vmax */
    if (output_q30 >  31129) output_q30 = 31129;  /* 31129/32768 ≈ 0.95 */
    if (output_q30 < -31129) output_q30 = -31129;

    return (int16_t)(output_q30 >> 15);  // Q30 → Q15
}
```

### 问题分析

1. `integral_q30` 累加不限制 — 即使输出做了限幅，积分累加器可以一直增/减到整数溢出
2. 缺少抗积分饱和 — 输出饱和后积分还在累加
3. **关键 bug：返回类型 `int16_t` 但没有检查溢出**，`output_q30 >> 15` 的值是 Q15 转换为 int16_t，但如果 output_q30=32000，右移15位后不是预期值

### 修复

```c
int16_t current_pi(int16_t ref_q15, int16_t meas_q15,
                   int16_t vdc_q15, int16_t vmax_q15)
{
    static int32_t integral_q26 = 0;     /* Q26 积分项，范围更大 */
    static int16_t prev_output_q15 = 0;

    int16_t error_q15 = ref_q15 - meas_q15;

    /* 比例项 */
    int32_t p_term_q26 = (int32_t)KP_Q15 * error_q15;   /* Q30→暂存 */

    /* 积分项 + 抗饱和 */
    int32_t i_term_q26 = integral_q26 + (int32_t)KI_Q15 * error_q15;
    // KI_Q15 * error_q15 = Q30; integral 在 Q30

    /* 预计算总输出 */
    int32_t output_q30 = p_term_q26 + integral_q26 + (int32_t)KI_Q15 * error_q15;

    /* 抗积分饱和：仅在输出未饱和时更新积分 */
    int16_t output_clamped_q15 = (int16_t)(output_q30 >> 15);
    if (output_clamped_q15 >  vmax_q15) output_clamped_q15 = vmax_q15;
    if (output_clamped_q15 < -vmax_q15) output_clamped_q15 = -vmax_q15;

    /* 如果输出未饱和，更新积分 */
    if ((output_q30 >> 15) == output_clamped_q15) {
        integral_q26 = i_term_q26;
    }

    return output_clamped_q15;
}
```

---

## 案例 7: 死区补偿极性判断反了

### 用户代码（有 Bug）

```c
/* 死区补偿：在 SVPWM 输出上加偏移 */
if (Iq > 0) {  // ← 应该用相电流方向，不是 Iq!
    /* 电流流向电机 → 加上补偿 */
    comp = DEADTIME_COMP;  // 正补偿
} else {
    comp = -DEADTIME_COMP; // 负补偿
}
V_alpha += comp;
V_beta  += comp;
```

### 问题分析

1. **不是 Iq 判断死区方向，而是相电流(Ia/Ib/Ic)的方向**
   - 死区效应发生在六路 PWM 各自切换时，每路 PWM 的死区补偿方向取决于流经该相桥臂的电流方向
   - Iq 是旋转坐标系下的量，不代表实际各相电流的方向
2. Vα、Vβ 加的是同一个补偿值 — 补偿应该加到三相 PWM 比较值 Ta/Tb/Tc 上，不是直接加在 Vαβ 上

### 修复

```c
/* 死区补偿应该在 SVPWM 比较值输出前，根据各相电流方向分别补偿 */
/* Ia, Ib, Ic 是实测相电流 */
int8_t comp_sign_a = (Ia > 0) ? 1 : -1;
int8_t comp_sign_b = (Ib > 0) ? 1 : -1;
int8_t comp_sign_c = (Ic > 0) ? 1 : -1;

/* 在计算完 Ta/Tb/Tc 后，加上死区补偿 */
uint16_t deadtime_ticks = (DEADTIME_NS * TIM_CLK_MHZ) / 1000;
Ta += comp_sign_a * deadtime_ticks;
Tb += comp_sign_b * deadtime_ticks;
Tc += comp_sign_c * deadtime_ticks;

/* 防止过调制后比较值超出范围 */
Ta = CLAMP(Ta, 0, PWM_PERIOD);
Tb = CLAMP(Tb, 0, PWM_PERIOD);
Tc = CLAMP(Tc, 0, PWM_PERIOD);
```

---

## 案例 8: 开环到闭环切换时角度跳变

### 用户代码（有 Bug）

```c
/* 开环阶段 */
theta_openloop += omega_ramp * Ts;
park_inv(Vd, Vq, theta_openloop, &Valpha, &Vbeta);

/* 检测到速度够了，直接切 */
if (omega_ramp > omega_min) {
    theta = theta_smo;  // ← 直接替换角度，可能跳变几十度!
}
```

### 问题分析

开环角度 θ_openloop 与 SMO 估算角度 θ_smo 可能差很大（几十到上百度的相位差）。直接切换导致：
- Vα/Vβ 瞬时跳变 → 电流冲击甚至过流
- Iq 从 0 跳到很大值 → 电机剧烈抖动

### 修复

```c
/* 方案1: 角度渐变过渡 (推荐) */
if (!closed_loop && transition_start) {
    float alpha = (float)transition_cnt / TRANSITION_STEPS; /* 0 → 1 */
    theta = theta_openloop * (1.0f - alpha) + theta_smo * alpha;
    transition_cnt++;
    if (transition_cnt >= TRANSITION_STEPS) {
        closed_loop = true;
    }
}

/* 方案2: 切换瞬间保持 Id 参考值不变，让电流环自然过渡 */
if (!closed_loop && omega_ramp > omega_min) {
    theta = theta_smo;
    Id_ref = Id_prev;   /* 保持在开环时的 Id 值 */
    Iq_ref = 0;         /* 闭环后逐步加 Iq 参考值 */
    closed_loop = true;
}
```

**额外检查：** 切换瞬间检查 `Iq` 是否会突变，必要时使用斜坡函数 (ramp) 逐步增加 Iq_ref。

---

## 调试流程总结

当用户提交 FOC 代码调试问题时，按以下优先级排查：

```
1. 检查变换公式 (Park/反Park 的 sin/cos 符号)
   └── 用手动转电机+打印 Id/Iq 验证

2. 检查角度计算 (电角度=机械角×极对数、角度归一化)
   └── 打印 θ 看是否顺滑单调变化

3. 检查 PID (Ts 是否正确、积分是否限幅、输出是否合理)
   └── 观察误差是否收敛、积分是否饱和

4. 检查 SVPWM (扇区值、Ta/Tb/Tc 范围)
   └── 检查扇区顺序: 3→1→5→4→6→2 反复

5. 检查定点Q格式 (乘法后右移位数、溢出保护)
   └── 用浮点版本和定点版本同时跑，对比输出差值

6. 检查启动逻辑 (开环角度、闭环切换平滑性)
   └── 抓取切换时刻的波形
```
