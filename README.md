# Lucy mechanical

Mechanical design studies and components for Lucy, the pet robot. This repository covers the physical structure and component mounts; robot software and electronics are managed separately.

## Status

The current source package is a fit-study revision, not a print release. Its internal components are on hold pending physical fit, hardware, cable and clearance checks. The source reports an earlier rail-gauge test, but the CAD studies themselves are not a completed assembly validation. Dimensions, device fit, material and print settings should be verified before making or loading parts.

The source revision uses the earlier name EVE. The outer ZIP filenames use Lucy; filenames and references inside the archives retain their original names.

## Assembly overview

The structure builds from the rim and ribbed deck through lower trusses and shoulder bridge, then the camera necklace, fixed neck and head floor. Above these are the compute carrier and spacers, followed by the roof and scanner mount. Optional face, shelf, sonar, audio/IMU and dock studies sit around that core.

![Whole robot CAD study](components/01_Whole_robot.png)

The image is a prior CAD study with a shell and loaded frame, not a finished exterior release. Device envelopes and fit-study parts are not proof of final hardware fit.

## Bottom-to-top trial

| Group | Parts and purpose | Fit-study notes |
| --- | --- | --- |
| 01 Rim and deck | B01A–F and B02: six distinct portal locations and the first ribbed deck | Verify hardware and loom before a dry fit. |
| 02 Trusses and bridge | B03L, B03R and B04: lower trusses and shoulder bridge | Start truss screws under the loose deck; leave B04 removable. |
| 03 Camera necklace | B05L, B05R, B06 and B07: necklace drops, shelf and OAK adapter blank | Assemble on B04 before final installation; check the actual camera, tripod depth and elbow. |
| 04 Fixed neck and floor | B11, B12, B34 and B13: fixed neck ring, cable tube, second neck chase and head floor | Stage rods and terminated cables first. |
| 05 Compute carrier | B141–B144, B15 and B26L/B26R: four 30 mm spacers, Orin Nano tray and edge keepers | Verify contact pads against the intended kit. |
| 06 Roof and LiDAR | B161–B164 and B17: four 89 mm spacers and A2M8 trial cap | Confirm the scanner before committing to the pattern. |

## Additional studies

The additional components cover the optional flat face and service rails, utility shelf, sonar, acoustic fittings, isolator samples, floor sensors and cold dock bar. The grouped source folders are 07_Touch_face_optional, 08_Utility_shelf, 09_Sonar, 10_Audio_IMU_and_power and 11_Drop_and_dock_trials. These are mechanical fit studies, not electrical designs.

Battery-related solids are deferred in the source package and excluded from the non-battery ZIPs. They are not a validated battery installation. Some parts are blanks or trial geometry intended to be checked against actual devices.

## Component packages

The 30-part frame/camera/compute/LiDAR set and the 26 additional interiors together make up the 56 non-battery STL set. The combined set duplicates those two subsets; do not print all three as separate inventories. The STEP archive contains individual aligned STEP counterparts for the 56 non-battery parts.

| Package | Contents |
| --- | --- |
| `Lucy_01_Frame_camera_Jetson_LIDAR_30_STLs.zip` | Core 30-part structural and device-mount study |
| `Lucy_02_Additional_interiors_26_STLs.zip` | Additional 26 non-battery interior studies |
| `Lucy_56_STLs_no_battery.zip` | Combined 56 non-battery STL set |
| `Lucy_Fusion_56_STEPs.zip` | Individual aligned STEP files for the 56 non-battery parts |
| `Component_order.csv` | IDs, quantities, roles, status, dimensions, source paths and checks before use |

## Working with the files

Open individual STLs as separate objects at 100% scale in millimetres. In the source export, XY is centred, minimum Z is at zero and assembly axes are retained. Orient each part deliberately in the slicer and check actual plate margins, supports, holes, nut pockets, material and nozzle before slicing. The ZIPs are component sets, not prepared plate layouts.

STEP studies represent alternatives or stages, not layers to stack on one another. Check interfaces and clearances with actual hardware, fasteners, cables and devices; the source component order lists checks for each part. Keep deferred items and unresolved fit studies separate from parts considered ready for manufacture.

## Scope

This repository is for Lucy's mechanical work. The current study does not establish a finished body, tested electronics, a validated battery design or a final exterior. Revisions should document physical tests and update component status as fit checks are completed.
