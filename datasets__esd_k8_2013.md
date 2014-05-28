##License

The esdportal_str API is made available under the Open Database License: http://opendatacommons.org/licenses/odbl/1.0/. Any rights in individual contents of the database are licensed under the Database Contents License unless otherwise noted: http://opendatacommons.org/licenses/dbcl/1.0/. See more at http://opendatacommons.org/licenses/odbl/summary/.

| Field                      | Type                   | Null | Key | Default | Extra | Notes |
|----------------------------|------------------------|------|-----|---------|-------|-------|
| buildingcode               | int(10) unsigned       | NO   | PRI | 0       |       |filterable via API via bcode param|
| buildingname               | varchar(255)           | YES  |     | NULL    |       |School Name|
| SchoolCategory             | varchar(255)           | YES  |     | NULL    |       |ESD-assigned School Category|
| entitytypename             | varchar(255)           | YES  |     | NULL    |       |School Type: LEA/PSA/Non-Public|
| entitycharteringagencyname | varchar(255)           | YES  |     | NULL    |       |Chartering Agency (W/A)|
| entityactualgrades         | varchar(255)           | YES  |     | NULL    |       |Actual Grades Served|
| total_enrollment           | int(10) unsigned       | YES  |     | NULL    |       |Total Enrollment (Fall 2012)|
| pr2_math                   | decimal(16,8) unsigned | YES  |     | NULL    |       |Math Proficiency Rate (2-Year Average)|
| pr2_math_pts               | int(10) unsigned       | YES  |     | NULL    |       |Math Points Earned|
| pr2_math_ptsps             | int(10) unsigned       | YES  |     | NULL    |       |Math Total Possible Points|
| pr2_ela                    | decimal(16,8) unsigned | YES  |     | NULL    |       |ELA (Reading + Writing) Proficiency Rate (2-Year Average)|
| pr2_ela_pts                | int(10) unsigned       | YES  |     | NULL    |       |English Points Earned|
| pr2_ela_ptsps              | int(10) unsigned       | YES  |     | NULL    |       |English Points Possible|
| pr2_other                  | decimal(16,8) unsigned | YES  |     | NULL    |       |Other (Science & Social Studies) Proficiency Rate (2-Year Average)|
| pr2_other_pts              | int(10) unsigned       | YES  |     | NULL    |       |Other Points Earned|
| pr2_other_ptsps            | int(10) unsigned       | YES  |     | NULL    |       |Other Points Possible|
| pts_status                 | int(10) unsigned       | YES  |     | NULL    |       |Total points earned in Status Category (pr2_math + pr2_ela + pr2_other)|
| ptspos_status              | int(10) unsigned       | YES  |     | NULL    |       |Total points possible in Status Category (pr2_math_ptsps + pr2_ela_ptsps + pr2_other_ptsps)|
| status_pct                 | decimal(16,8) unsigned | YES  |     | NULL    |       |Status percentage grade (pts_status/ptspos_status)|
| status_ltrgrade            | varchar(255)           | YES  |     | NULL    |       |Status Letter Grade|
| plc_comp                   | decimal(16,8) unsigned | YES  |     | NULL    |       |Performance Level Change Score
|
| plc_comp_pts               | int(10) unsigned       | YES  |     | NULL    |       |plc_comp points earned
|
| plc_comp_ptsps             | int(10) unsigned       | YES  |     | NULL    |       |plc_comp total possible points
|
| bench_comp                 | decimal(16,8) unsigned | YES  |     | NULL    |       |NWEA/Scantron Pct Meeting Growth Target
|
| bench_comp_pts             | int(10) unsigned       | YES  |     | NULL    |       |bench_comp points earned|
| bench_comp_ptsps           | int(10) unsigned       | YES  |     | NULL    |       |bench_comp points possible|
| pts_progress               | int(10) unsigned       | YES  |     | NULL    |       |Total points earned in Progress category (plc_comp_pts + bench_comp_pts)|
| ptspos_progress            | int(10) unsigned       | YES  |     | NULL    |       |Total possible points in Progress category (plc_comp_ptsps + bench_comp_ptsps)|
| progress_pct               | decimal(16,8) unsigned | YES  |     | NULL    |       |Progress percentage grade (pts_progress/ptspos_progress)|
| progress_ltrgrade          | varchar(255)           | YES  |     | NULL    |       |Progress Letter Grade|
| site_s                     | decimal(16,8) unsigned | YES  |     | NULL    |       |Site Visit Average Score|
| site_s_pts                 | int(10) unsigned       | YES  |     | NULL    |       |site_s points earned|
| site_s_ptsps               | int(10) unsigned       | YES  |     | NULL    |       |site_s total points possible|
| net5e_1213                 | int(11)                | YES  |     | NULL    |       |Net 5E (2012-13) Score|
| net5e_1213_pts             | int(10) unsigned       | YES  |     | NULL    |       |net5e_1213 points earned|
| net5e_1213_ptsps           | int(10) unsigned       | YES  |     | NULL    |       |net5e_1213 total points possible|
| five_e_grwth               | decimal(16,8)          | YES  |     | NULL    |       |Five E Growth Score|
| five_e_grwth_pts           | int(10) unsigned       | YES  |     | NULL    |       |five_e_grwth points earned|
| five_e_grwth_ptsps         | int(10) unsigned       | YES  |     | NULL    |       |five_e_grwth total points possible|
| pts_culture                | int(10) unsigned       | YES  |     | NULL    |       |Total points earned in Culture category (site_s_pts + net5e_1213_pts + five_e_grwth_pts)|
| ptspos_culture             | int(10) unsigned       | YES  |     | NULL    |       |Total points possible in Culture category (site_s_ptsps + net5e_1213_ptsps + five_e_grwth_ptsps)|
| culture_pct                | decimal(16,8) unsigned | YES  |     | NULL    |       |Culture percentage grade (pts_culture/ptspos_culture)|
| culture_ltrgrade           | varchar(255)           | YES  |     | NULL    |       |Culture letter grade|
| econdis_pct                | decimal(16,8) unsigned | YES  |     | NULL    |       |Percent economic disadvantage students|
| sped_pct                   | decimal(16,8) unsigned | YES  |     | NULL    |       |Percent special education students|
| ell_pct                    | decimal(16,8) unsigned | YES  |     | NULL    |       |Percent english language learner students|
| studchrs                   | decimal(16,8) unsigned | YES  |     | NULL    |       |Summary student characteristics value (econdis_pct + sped_pct + ell_pct)|
| studchrs_pts               | int(10) unsigned       | YES  |     | NULL    |       |studchrs points earned|
| pts_earned                 | int(10) unsigned       | YES  |     | NULL    |       |Total Points Earned|
| pts_possible               | int(10) unsigned       | YES  |     | NULL    |       |Total Points Possible|
| turnaround_pts_earned      | int(10) unsigned       | YES  |     | NULL    |       |Total Turnaround Points Earned (pts_earned - pts_status)|
| turnaround_pts_possible    | int(10) unsigned       | YES  |     | NULL    |       |Total Turnaround Points Possible (pts_possible - ptspos_status)|
| mature_pct                 | decimal(16,8) unsigned | YES  |     | NULL    |       |Percentage Grade (Mature Schools)|
| turnaround_pct             | decimal(16,8) unsigned | YES  |     | NULL    |       |Percentage Grade (Turnaround Schools)|
| newschool_pct              | decimal(16,8) unsigned | YES  |     | NULL    |       |Percentage Grade (New Schools)|
| mature_ltrgrade            | varchar(255)           | YES  |     | NULL    |       |Mature Schools Letter Grade|
| turnaround_designation     | varchar(255)           | YES  |     | NULL    |       |Turnaround Schools Designation|
| newschool_designation      | varchar(255)           | YES  |     | NULL    |       |New Schools Designation|
