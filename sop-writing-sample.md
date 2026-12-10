# Standard Operating Procedure: Mass and Test a Hub Dynamometer

*Writing sample by Suzanne Ammirati, CPTC*

- **Document type:** Standard operating procedure (SOP)
- **Revision:** A
- **Revision date:** December 10, 2026
- **Prepared by:** Suzanne Ammirati, CPTC
- **Source:** Adapted from hub dynamometer build instructions (draft, September 2026). Company names, part numbers, software product names, and photos have been removed.

## 1. Purpose

This procedure describes how to mass the eddy current brake on the massing station and how to run the functional test on a completed pair of hub dynamometers (dynos) before they ship. Following it keeps each unit's mass number, serial tag, and production records accurate and traceable.

## 2. Scope

This procedure applies to production builds of left-hand and right-hand hub dynos. It starts after the eddy current brake has been assembled and wired, and it ends when the tested dynos are back in the crating area. Brake assembly, final dyno assembly, and crating are not covered here.

## 3. Responsibilities

**Production technician:** Performs every step in this procedure, verifies each reading, and completes the Production Sheet and production log.

## 4. Definitions

| Term | Definition |
| --- | --- |
| **Eddy current brake** | The braking unit of the hub dyno. The source instructions also call it the retarder. |
| **Massing** | Spinning the brake with a dropped weight while the massing program measures it, to determine the brake's mass number. |
| **Mass number** | The value the massing program reports for the brake. It is stamped into the frame. |
| **BOM** | Bill of materials: the list of parts for the build. |
| **Production Sheet** | The build record completed for each unit. |
| **Work traveler** | The document that travels with the build and lists its components and serial numbers. |

## 5. Safety

- Lift the brake only with the crane and chains attached to the eye bolts.
- Before each lift, make sure the chains are not binding or riding on the brake coils.
- Move the crate with a forklift.
- Follow your facility's lifting and equipment safety rules at all times.

## 6. Equipment and Materials

- Crane, chains, and forklift
- Massing station: massing table, drop weight, red stop bar, lever, switch, and orange and yellow buttons
- Two button-head Allen bolts and the production cable adapter
- Computer with the shop software, the dyno control program, and the massing program
- Serial tag, four rivets, stamp set, and alignment plate
- BOM, Production Sheet, and the clipboard production log
- Two-part data cable, large test cable, large power cord, main control box, and pendant
- Zip ties

## 7. Procedure

### 7.1 Mount the brake on the massing station

1. Attach the crane chains to the brake's eye bolts and lift the brake.
2. Move the brake to the massing station and set it on the table. As you lower it, line up the two bolt holes on the inside of the frame and slip on the drive-line at the same time.
3. Secure the brake to the frame with two button-head Allen bolts.
4. Connect the production cable adapter to the retarder driver and to the retarder cable.
5. Check that the splined adapter is square to the frame so that it spins true.

### 7.2 Run up the brake

{: start="6"}
6. Log in to the computer. Open the shop software, and then open the dyno control program.
7. Flip the lever to the left, and set the switch to OFF.
8. Press the orange button, and then press the yellow button to start the brake run-up.
9. Run the brake up to 60 MPH, as shown on the computer screen.
10. Flip the lever to the right, and set the switch to ON.

### 7.3 Mass the brake

{: start="11"}
11. Open the massing program.
12. Select the dyno model from the drop-down list.
13. Record the next production number on the clipboard log and in the massing program.
14. Prepare the weight for dropping.
15. Click **Begin Massing**.
16. Pull the red stop bar to drop the weight and spin the brake.
17. While the program masses the brake, check the parts against the BOM and fill out the Production Sheet.

### 7.4 Tag the brake

{: start="18"}
18. Stamp the serial tag, and attach it to the frame with four rivets.
19. Place the alignment plate on the brake, and stamp the mass number into the frame. Record the four digits after the decimal point.

### 7.5 Remove the brake from the massing station

{: start="20"}
20. Disconnect the brake from the massing table.
21. Attach the crane chains to the eye bolts.

    > **Caution:** Make sure the chains are not binding or riding on the coils.

22. Lift the brake slightly, and disconnect the drive-line from the brake shaft.

### 7.6 Run the functional test

**Prerequisite:** Before you start, both completed dynos must be secured in their shipping crate.

{: start="23"}
23. Set the large test cable and one two-part data cable on the crate.
24. Use the forklift to move the crate, with both dynos, to the scale.
25. Separate the two halves of the data cable. Connect one half to a dyno and the other half to the main control box on the massing station.
26. Connect the large power cord to the dyno and to the station.
27. Verify that the green connection light on the brake driver is on.
28. Open the shop software and the dyno control program.
29. Verify the speed reading manually.
30. Click **Load Test**, and verify the torque reading.
31. Use the pendant to spin and stop the brake, and verify that the brake operates correctly.

**Right-hand dyno:** To test the right-hand dyno, continue with steps 32 through 37.

{: start="32"}
32. Move the CAN cables on the main control box to the second position. A warning appears on the screen once they are connected.
33. Click **Support > Information**, and then select **Advanced**.
34. Select the **Drum 2 Retarder Enabled** check box, and clear the **Drum 1** check box.
35. Click **Apply**.
36. Repeat steps 27 through 31.
37. When testing is complete, return to the **Information** tab. Select **Drum 1**, and clear **Drum 2**.
38. Use the forklift to move the crate back to the crating area.
39. Remove the pickup cards, and wrap them for safe travel. Keep the hardware with the pickup cards.
40. Secure the pickup card cable with a zip tie.

## 8. Records

| Record | Where it is kept | Step |
| --- | --- | --- |
| Production number | Clipboard production log and massing program | 13 |
| Production Sheet | Build record for the unit | 17 |
| Serial tag | Riveted to the brake frame | 18 |
| Mass number (four decimal places) | Stamped into the brake frame | 19 |

## 9. Revision History

| Rev | Date | Author | Description of change |
| --- | --- | --- | --- |
| A | 12/10/2026 | S. Ammirati | Initial SOP. Adapted from the hub dyno build instructions draft dated 09/24/2026 and de-identified for use as a writing sample. |

---

[Back to portfolio home](./)
