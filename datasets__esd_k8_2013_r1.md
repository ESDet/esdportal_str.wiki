| Field              | Type                   | Null | Key | Default | Extra | Notes |
|--------------------|------------------------|------|-----|---------|-------|-------|
| buildingcode       | int(10) unsigned       | NO   | PRI | 0       |       | MDE-assigned building code (State ID) |
| buildingname       | varchar(255)           | YES  |     | NULL    |       | School name (ESD's "technical" school name) |
| SchoolCategory     | varchar(255)           | YES  |     | NULL    |       | ESD School Category |
| total_pct          | decimal(16,8) unsigned | YES  |     | NULL    |       | Cumulative Percentage - For mature/new: sum of status_partpct, progress_partpct, culture_partpct, and other_partpct, divided by 100. For turnaround schools: sum of progress_partpct, culture_partpct, and altother_partpct, divded by 70. To make the calculation of their other points fair, turnaround schools' other points are scaled to 7, instead of 10 (that total is "altother_partpct"). That way, student characteristics can contribute up to a 10% boost in your total_pct for both mature/new (10 out of 100) and turnaround (7 out of 70). |
| total_ltrgrade     | varchar(255)           | YES  |     | NULL    |       | Cumulative Letter Grade |
| status_pct         | decimal(16,8) unsigned | YES  |     | NULL    |       | Status Category Percentage - pts_status divded by ptspos_status |
| status_ltrgrade    | varchar(255)           | YES  |     | NULL    |       | Status Category Letter Grade |
| progress_pct       | decimal(16,8) unsigned | YES  |     | NULL    |       | Progress Category Percentage - pts_progress divded by ptspos_progress |
| progress_ltrgrade  | varchar(255)           | YES  |     | NULL    |       | Progress Category Letter Grade |
| culture_pct        | decimal(16,8) unsigned | YES  |     | NULL    |       | Culture Category Percentage - pts_culture divded by ptspos_culture |
| culture_ltrgrade   | varchar(255)           | YES  |     | NULL    |       | Culture Category Letter Grade |
| status_partpct     | decimal(16,8) unsigned | YES  |     | NULL    |       | Weighted Status Category Percentage - status_pct multipled by 30 |
| progress_partpct   | decimal(16,8) unsigned | YES  |     | NULL    |       | Weighted Progress Category Percentage - progress_pct multipled by 40 |
| culture_partpct    | decimal(16,8) unsigned | YES  |     | NULL    |       | Weighted Culture Category Percentage - culture_pct multipled by 30 |
| other_partpct      | decimal(16,8) unsigned | YES  |     | NULL    |       | Weighted Other Category Percentage - equal to pts_other |
| esd_schid          | varchar(255)           | YES  |     | NULL    |       | Researcher-Created School ID - This is a perfunctory ID created by Basis to identify multi-campus schools (i.e. multi-campus schools have the same esd_schid). |
| multicampus        | tinyint(3) unsigned    | YES  |     | NULL    |       | Flag to identify schools whose scores will be combined - This flags only the "component" schools, not the created observation that is average of all the component schools. |
| pr2_math           | decimal(16,8) unsigned | YES  |     | NULL    |       | MEAP Math Proficiency Raw Score |
| pr2_math_pts       | int(10) unsigned       | YES  |     | NULL    |       | MEAP Math Proficiency Points Earned |
| pr2_math_ptsps     | int(10) unsigned       | YES  |     | NULL    |       | MEAP Math Proficiency Points Possible |
| pr2_ela            | decimal(16,8) unsigned | YES  |     | NULL    |       | MEAP ELA Proficiency Raw Score |
| pr2_ela_pts        | int(10) unsigned       | YES  |     | NULL    |       | MEAP ELA Proficiency Points Earned |
| pr2_ela_ptsps      | int(10) unsigned       | YES  |     | NULL    |       | MEAP ELA Proficiency Points Possible |
| pr2_other          | decimal(16,8) unsigned | YES  |     | NULL    |       | MEAP Other Proficiency Raw Score |
| pr2_other_pts      | int(10) unsigned       | YES  |     | NULL    |       | MEAP Other Proficiency Points Earned |
| pr2_other_ptsps    | int(10) unsigned       | YES  |     | NULL    |       | MEAP Other Proficiency Points Possible |
| status_merge       | int(10) unsigned       | YES  |     | NULL    |       | Stata Merge Flag for Status Category (1 = no successful match to status scores found, 3 = successful match to status scores found) - Scores in each category are calculated and compiled into separate data sets. Then, using the school universe file as the "master" file, the category-specific datasets are merged against the universe file. These flags indicate whether or not each school in the universe found a successful match in the category-specific datasets. schools with a *_merge variable of 1 did not have a successful match, and therefore, had no status data. |
| pts_status         | int(10) unsigned       | YES  |     | NULL    |       | Total Status Points Earned |
| ptspos_status      | int(10) unsigned       | YES  |     | NULL    |       | Total Status Points Possible |
| bench_comp         | decimal(16,8) unsigned | YES  |     | NULL    |       | NWEA/Scantron Raw Score |
| bench_comp_pts     | int(10) unsigned       | YES  |     | NULL    |       | NWEA/Scantron Points Earned |
| bench_comp_ptsps   | int(10) unsigned       | YES  |     | NULL    |       | NWEA/Scantron Total Points Possible |
| plc_comp           | decimal(16,8) unsigned | YES  |     | NULL    |       | MEAP Growth Raw Score |
| plc_comp_pts       | int(10) unsigned       | YES  |     | NULL    |       | MEAP Growth Points Earned |
| plc_comp_ptsps     | int(10) unsigned       | YES  |     | NULL    |       | MEAP Growth Total Points Possible |
| progress_merge     | int(10) unsigned       | YES  |     | NULL    |       | Stata Merge Flag for Progress Category (1 = no successful match to status scores found, 3 = successful match to status scores found) |
| pts_progress       | int(10) unsigned       | YES  |     | NULL    |       | Total Progress Points Earned |
| ptspos_progress    | int(10) unsigned       | YES  |     | NULL    |       | Total Progress Points Possible |
| site_s             | decimal(16,8) unsigned | YES  |     | NULL    |       | Site Visit Raw Score |
| site_s_pts         | int(10) unsigned       | YES  |     | NULL    |       | Site Visit Points Earned |
| site_s_ptsps       | int(10) unsigned       | YES  |     | NULL    |       | Site Visit Total Points Possible |
| net5e_1213         | int(11)                | YES  |     | NULL    |       | Net 5E Raw Score |
| net5e_1213_pts     | int(10) unsigned       | YES  |     | NULL    |       | Net 5E Points Earned |
| net5e_1213_ptsps   | int(10) unsigned       | YES  |     | NULL    |       | Net 5E Total Points Possible |
| five_e_grwth       | decimal(16,8)          | YES  |     | NULL    |       | 5E Growth Raw Score |
| five_e_grwth_pts   | int(10) unsigned       | YES  |     | NULL    |       | 5E Growth Points Earned |
| five_e_grwth_ptsps | int(10) unsigned       | YES  |     | NULL    |       | 5E Growth Total Points Possible |
| culture_merge      | int(10) unsigned       | YES  |     | NULL    |       | Stata Merge Flag for Culture Category (1 = no successful match to status scores found, 3 = successful match to status scores found) - These will all be 3s. |
| pts_culture        | int(10) unsigned       | YES  |     | NULL    |       | Total Culture Points Earned |
| ptspos_culture     | int(10) unsigned       | YES  |     | NULL    |       | Total Culture Points Possible |
| studchrs           | decimal(16,8) unsigned | YES  |     | NULL    |       | Student Characteristics Raw Score |
| studchrs_pts       | int(10) unsigned       | YES  |     | NULL    |       | Student Characteristics Points |
| pts_other          | int(10) unsigned       | YES  |     | NULL    |       | Total Other Points Earned |
| other_merge        | int(10) unsigned       | YES  |     | NULL    |       | Stata Merge Flag for Other Category (1 = no successful match to status scores found, 3 = successful match to status scores found) |
| pts_possible       | int(10) unsigned       | YES  |     | NULL    |       | Total Points Possible |
| altother_partpct   | int(10) unsigned       | YES  |     | NULL    |       |
| total_pct_org      | decimal(16,8) unsigned | YES  |     | NULL    |       | same as total_pct - This is a left-over variable from some other methodology checks we were running. It should be identical to the total_pct variable and can be dropped |
| lowstat_pct        | decimal(16,8) unsigned | YES  |     | NULL    |       | Lowest Academic Category Percentage (Status or Progress) - This takes the value of the lower of status_pct or progress_pct |
| lowstat_ltrgrade   | varchar(255)           | YES  |     | NULL    |       | Lowest Academic Category Letter Grade (Status or Progress) - This takes the value of the lower of status_ltrgrade or progress_ltrgrade |
