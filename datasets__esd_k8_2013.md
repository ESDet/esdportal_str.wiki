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
| plc_comp                   | decimal(16,8) unsigned | YES  |     | NULL    |       |
| plc_comp_pts               | int(10) unsigned       | YES  |     | NULL    |       |
| plc_comp_ptsps             | int(10) unsigned       | YES  |     | NULL    |       |
| bench_comp                 | decimal(16,8) unsigned | YES  |     | NULL    |       |
| bench_comp_pts             | int(10) unsigned       | YES  |     | NULL    |       |
| bench_comp_ptsps           | int(10) unsigned       | YES  |     | NULL    |       |
| pts_progress               | int(10) unsigned       | YES  |     | NULL    |       |
| ptspos_progress            | int(10) unsigned       | YES  |     | NULL    |       |
| progress_pct               | decimal(16,8) unsigned | YES  |     | NULL    |       |
| progress_ltrgrade          | varchar(255)           | YES  |     | NULL    |       |
| site_s                     | decimal(16,8) unsigned | YES  |     | NULL    |       |
| site_s_pts                 | int(10) unsigned       | YES  |     | NULL    |       |
| site_s_ptsps               | int(10) unsigned       | YES  |     | NULL    |       |
| net5e_1213                 | int(11)                | YES  |     | NULL    |       |
| net5e_1213_pts             | int(10) unsigned       | YES  |     | NULL    |       |
| net5e_1213_ptsps           | int(10) unsigned       | YES  |     | NULL    |       |
| five_e_grwth               | decimal(16,8)          | YES  |     | NULL    |       |
| five_e_grwth_pts           | int(10) unsigned       | YES  |     | NULL    |       |
| five_e_grwth_ptsps         | int(10) unsigned       | YES  |     | NULL    |       |
| pts_culture                | int(10) unsigned       | YES  |     | NULL    |       |
| ptspos_culture             | int(10) unsigned       | YES  |     | NULL    |       |
| culture_pct                | decimal(16,8) unsigned | YES  |     | NULL    |       |
| culture_ltrgrade           | varchar(255)           | YES  |     | NULL    |       |
| econdis_pct                | decimal(16,8) unsigned | YES  |     | NULL    |       |
| sped_pct                   | decimal(16,8) unsigned | YES  |     | NULL    |       |
| ell_pct                    | decimal(16,8) unsigned | YES  |     | NULL    |       |
| studchrs                   | decimal(16,8) unsigned | YES  |     | NULL    |       |
| studchrs_pts               | int(10) unsigned       | YES  |     | NULL    |       |
| pts_earned                 | int(10) unsigned       | YES  |     | NULL    |       |
| pts_possible               | int(10) unsigned       | YES  |     | NULL    |       |
| turnaround_pts_earned      | int(10) unsigned       | YES  |     | NULL    |       |
| turnaround_pts_possible    | int(10) unsigned       | YES  |     | NULL    |       |
| mature_pct                 | decimal(16,8) unsigned | YES  |     | NULL    |       |
| turnaround_pct             | decimal(16,8) unsigned | YES  |     | NULL    |       |
| newschool_pct              | decimal(16,8) unsigned | YES  |     | NULL    |       |
| mature_ltrgrade            | varchar(255)           | YES  |     | NULL    |       |
| turnaround_designation     | varchar(255)           | YES  |     | NULL    |       |
| newschool_designation      | varchar(255)           | YES  |     | NULL    |       |
