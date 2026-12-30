# Model notes — LAB 61 (educational, simplified models labelled)

Educational only. Not battery/BMS/charging design, not safety certification, no
instructions for building/modifying battery packs or bypassing protection systems.

## 1 Pack sizing (nominal, simplified)
`V=S·V_cell`, `Ah=P·Ah_cell`, `E=V·Ah/1000 kWh`, `m=S·P·m_cell·overhead`
(overhead is a user-entered labelled estimate for housing/cooling/wiring),
specific energy `E·1000/m Wh/kg`, C-rate `P_kW/E_kWh`,
usable `E·(SOCmax−SOCmin)/100`. No discharge curve, temperature, aging or
cell-to-cell variation.

## 2 Range & consumption
Direct Wh/km, or labelled simplified steady-speed road load:
`F=Crr·m·g·cosθ+½ρCdA·v²+m·g·sinθ` (ρ=1.225 kg/m³, g=9.81 m/s²),
battery power `F·v/η_drive+P_aux`, `Wh/km=P_batt(kW)·1000/v(km/h)`.
Range `E_usable·1000/(Wh/km)`. Cost and CO₂ use user-entered price/grid factor
(labelled input-dependent). No acceleration, wind, tyre-pressure or HVAC
transients in steady mode.

## 3 Motor & performance (simplified)
`T_wheel=T_motor·gear·η`, `F=T_wheel/r`. Top speed solves `P_wheel=F_road(v)·v`
(0% grade) by bisection. 0–100 integrates `a=(min(F_cap,P/v)−F_road)/m` with
dt=0.005 s (labelled simplified). Gradeability from
`sinθ=(F_cap−Crr·m·g)/(m·g)`, reported as tanθ·100%. No rpm limit, tyre slip,
weight transfer or power derating.

## 4 Charging (simplified taper)
Energy added `E_pack·ΔSOC/100`; grid energy divides by charging efficiency.
Constant-power time at `P_charger·η`. Taper model (labelled simplified):
full power to 80% SOC, linear taper to 25% of power at 100% SOC, integrated
numerically over SOC. Real charge curves depend on cell, temperature and BMS.

## 5 Thermal (lumped, simplified)
`Q=I²R`, steady `ΔT=Q/hA`, transient `T=T_amb+ΔT(1−e^(−t/τ))`,
`τ=m_pack·cp/hA`. Single lumped node with user-entered R, hA, cp — not a
thermal design/safety tool and not a prediction of real cell temperatures.

## 6 Degradation (empirical, simplified)
`EFC=cycles/yr·years·DoD`; cycle fade `EFC·k` (k user-entered %/EFC);
calendar rate `base·2^((T−25)/10)·(0.5+SOC_avg/100)` %/yr (simplified
Arrhenius style); SOH `max(0,100−fades)`. Educational estimate only — not a
life prediction or warranty.

## 7 Regen (simplified)
`E_kin=½m(v1²−v2²)`, descent `E=mgh`; recovered `E·η_regen·blend share`.
No motor/battery power limits or low-speed cut-off.

## 8 Drive-cycle CSV (strict)
Header exactly `time_s,speed_kmh` or `time_s,speed_kmh,elevation_m`; strictly
increasing time; speed 0–400 km/h; elevation −500…9000 m; strict numeric
cells (quoted fields parsed, BOM stripped, 5000-row cap, no silent
normalization). Distance trapezoidal. Energy is a labelled road-load model
estimate: per-segment `F=m·a+F_road(v_mid, grade from elevation)`,
positive wheel power ÷ drivetrain efficiency, negative × regen efficiency
capped at the entered regen power cap. Not a measurement.
