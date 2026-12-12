# VDC software lines

Status 2026-12-12. One GitHub repository, `windrose-ai/vdc-open`.

The application source in this repository is one factory build. The other lines are listed here. Their files stay on the Windrose Software drive until a build is added on purpose.

## In this repository

| Build | MCU | Region | Model revision | Path |
|---|---|---|---|---|
| V1.1.03L GLB | GLB (格雷博) | domestic, not Oversea | 1.3167 | `model-c/`, `calibration/` |

Source package: factory flash package `260228L_5.03`, directory `260228L_GLB`, model `WH11_12_15_VDC_V1_1_03L_GLB_BW`.

The HighTec hex of that build has md5 `30a8fc7a097a547161b95e754375f15d` (see `MANIFEST.md`).

Part number 2108100X9D01. Chip Infineon AURIX TC297TP.

Not in this repository, per the 2026-11-12 manifest: the Simulink `.slx`, the supplier board-support libraries, Infineon iLLD, and hex / elf / map.

## Factory package 260228L_5.03 — four flash directories

Drive archive `1KfZbnGBL4UMIFXbi2IJLox1ZmEP72Ux8`.

| Directory | Software name | In this repository |
|---|---|---|
| `260228L_GLB` | V1_1_03L_GLB | yes |
| `260228L_HD` | V1_1_03L_HD | no |
| `260228L_Oversea_GLB` | V02_50_03L_GLB | no |
| `260228L_Oversea_HD` | V02_50_03L_HD | no |

Names used in the Drive study (`repo-team` `memory/agent-telematics/vdc-study/`, files 05 and 12):

- GLB is the 格雷博 MCU build. HD is the 汉德 MCU build. The first-generation Hande controller is 依思普林 (Espiritek).
- `V1_1_xx` is the domestic label. `V02_50_xx` is the Oversea label. For 01L / 02L / 03L they are two labels of the same build, aligned by the dated folder (`1015L`, `260228L`).
- `BW_0` is CN/EU. `BW_1` is US. In the `1015L` package, `EU.m` and `USA.m` follow the ZFType config word.

A2L name-set comparison in that study, file 05:

- V1_1_03L_HD_BW_0 (model 1.3083) to V1_1_03L_GLB_BW_0 (model 1.3167): measurement names unchanged. GLB has 8 characteristics the HD file does not, including `TCU_MCU*_D1_Rate_Accele_En_Val` and `MCU1_TCU1_ShiftRQ_Switch_val`, and drops 3.
- V02_50_03L_GLB_BW_0 (model 1.3094) to V1_1_03L_GLB_BW_0 (model 1.3167): V1_1 adds `QCM_Bat1..6RelayCutReq`.

## Other lines on Drive, not in git

Drive folder Windrose Software › 整车控制 VCU, id `1Pgtnvtdw5Vkmc4VhUGdyNsL6qHN5XIzs`.

The Feishu flash library was copied there on 2026-11-11: folder `1rojSJFvFlvbyM2AazqWfZVoSBi4BzutK`, 539 files. Common packs named in study file 12:

- `VDC软件刷写包_1015L_5.0`: GLB, HD, Oversea_GLB (EU.m), Oversea_GLB (USA.m), Oversea_HD (EU.m), Oversea_HD (USA.m).
- `VDC软件刷写包_1015L_DeleteAGM_02_5.02_hy`: the same variant split, name contains DeleteAGM.
- `VDC软件刷写包_260228L_5.03(V1.1.03L)`: the four directories in the table above.
- Per-truck copies under WH11, WH12, WH13, WH14, WH15, each with `00_往期程序`.

The study file 05 lists 101 A2L files. Later builds named there and not in this repository:

- `V1_1_03L_GLB_BW_3`, model 1.3180, generated 2026-04-09. The only A2L in that list with the SOC estimator signals.
- `V1_1_03L_GLB_BW_17`, model 1.3229, generated 2026-06-03. EcoCoder v2.9.16 R3-alpha87, target EV82397B01. Hex address map differs from the TC297 line.
- Named inside archives and not read: `V1_1_02L_GLB_BW_26` (2026-06-17) and `V1_1_03L_GLB_BW_1` (2026-04-16).

Older platforms in the same Drive folder. They are not this ECU:

- iEV7S / iEVS4 VCU: Freescale MC9S12XEP100.
- YK_VBU / xFlash (VDC v3.0): filename token `5775E`.
- `02-VDC_Init.c`: NXP S32K344.
- E700 VDCU: 优控 TC397. Catalog name for the next box is EV22387B01. It is not EV22297A.

## What stays off git

- Hex, elf, and map stay on Drive. The 2026-11-12 manifest treats them as build artifacts.
- Supplier libraries and board-support source stay out. They are not Windrose's to publish.
- The Simulink `.slx` stays on Drive. The manifest says to add it with Git LFS only after the release scope is confirmed.

The file-by-file read is `repo-team` `memory/agent-telematics/vdc-study/`. This page only records which build is in GitHub.
