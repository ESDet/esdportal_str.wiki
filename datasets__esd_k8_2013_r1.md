| Field              | Type                   | Null | Key | Default | Extra | Notes |
|--------------------|------------------------|------|-----|---------|-------|-------|
| buildingcode       | int(10) unsigned       | NO   | PRI | 0       |       | MDE-assigned building code (State ID) |
| buildingname       | varchar(255)           | YES  |     | NULL    |       | School name (ESD's "technical" school name) |
| SchoolCategory     | varchar(255)           | YES  |     | NULL    |       | ESD School Category |
| total_pct          | decimal(16,8) unsigned | YES  |     | NULL    |       | Cumulative Percentage - For mature/new: sum of status_partpct, progress_partpct, culture_partpct, and other_partpct, divided by 100. For turnaround schools: sum of progress_partpct, culture_partpct, and altother_partpct, divded by 70. To make the calculation of their other points fair, turnaround schools' other points are scaled to 7, instead of 10 (that total is "altother_partpct"). That way, student characteristics can contribute up to a 10% boost in your total_pct for both mature/new (10 out of 100) and turnaround (7 out of 70). |
| total_ltrgrade     | varchar(255)           | YES  |     | NULL    |       | Cumulative Letter Grade |
| status_pct         | decimal(16,8) unsigned | YES  |     | NULL    |       | Status Category Percentage - pts_status divded by ptspos_status |
| status_ltrgrade    | varchar(255)           | YES  |     | NULL    |       | Status Category Letter Grade |
| progress_pct       | decimal(16,8) unsigned | YES  |     | NULL    |       |
| progress_ltrgrade  | varchar(255)           | YES  |     | NULL    |       |
| culture_pct        | decimal(16,8) unsigned | YES  |     | NULL    |       |
| culture_ltrgrade   | varchar(255)           | YES  |     | NULL    |       |
| status_partpct     | decimal(16,8) unsigned | YES  |     | NULL    |       |
| progress_partpct   | decimal(16,8) unsigned | YES  |     | NULL    |       |
| culture_partpct    | decimal(16,8) unsigned | YES  |     | NULL    |       |
| other_partpct      | decimal(16,8) unsigned | YES  |     | NULL    |       |
| esd_schid          | varchar(255)           | YES  |     | NULL    |       |
| multicampus        | tinyint(3) unsigned    | YES  |     | NULL    |       |
| pr2_math           | decimal(16,8) unsigned | YES  |     | NULL    |       |
| pr2_math_pts       | int(10) unsigned       | YES  |     | NULL    |       |
| pr2_math_ptsps     | int(10) unsigned       | YES  |     | NULL    |       |
| pr2_ela            | decimal(16,8) unsigned | YES  |     | NULL    |       |
| pr2_ela_pts        | int(10) unsigned       | YES  |     | NULL    |       |
| pr2_ela_ptsps      | int(10) unsigned       | YES  |     | NULL    |       |
| pr2_other          | decimal(16,8) unsigned | YES  |     | NULL    |       |
| pr2_other_pts      | int(10) unsigned       | YES  |     | NULL    |       |
| pr2_other_ptsps    | int(10) unsigned       | YES  |     | NULL    |       |
| status_merge       | int(10) unsigned       | YES  |     | NULL    |       |
| pts_status         | int(10) unsigned       | YES  |     | NULL    |       |
| ptspos_status      | int(10) unsigned       | YES  |     | NULL    |       |
| bench_comp         | decimal(16,8) unsigned | YES  |     | NULL    |       |
| bench_comp_pts     | int(10) unsigned       | YES  |     | NULL    |       |
| bench_comp_ptsps   | int(10) unsigned       | YES  |     | NULL    |       |
| plc_comp           | decimal(16,8) unsigned | YES  |     | NULL    |       |
| plc_comp_pts       | int(10) unsigned       | YES  |     | NULL    |       |
| plc_comp_ptsps     | int(10) unsigned       | YES  |     | NULL    |       |
| progress_merge     | int(10) unsigned       | YES  |     | NULL    |       |
| pts_progress       | int(10) unsigned       | YES  |     | NULL    |       |
| ptspos_progress    | int(10) unsigned       | YES  |     | NULL    |       |
| site_s             | decimal(16,8) unsigned | YES  |     | NULL    |       |
| site_s_pts         | int(10) unsigned       | YES  |     | NULL    |       |
| site_s_ptsps       | int(10) unsigned       | YES  |     | NULL    |       |
| net5e_1213         | int(11)                | YES  |     | NULL    |       |
| net5e_1213_pts     | int(10) unsigned       | YES  |     | NULL    |       |
| net5e_1213_ptsps   | int(10) unsigned       | YES  |     | NULL    |       |
| five_e_grwth       | decimal(16,8)          | YES  |     | NULL    |       |
| five_e_grwth_pts   | int(10) unsigned       | YES  |     | NULL    |       |
| five_e_grwth_ptsps | int(10) unsigned       | YES  |     | NULL    |       |
| culture_merge      | int(10) unsigned       | YES  |     | NULL    |       |
| pts_culture        | int(10) unsigned       | YES  |     | NULL    |       |
| ptspos_culture     | int(10) unsigned       | YES  |     | NULL    |       |
| studchrs           | decimal(16,8) unsigned | YES  |     | NULL    |       |
| studchrs_pts       | int(10) unsigned       | YES  |     | NULL    |       |
| pts_other          | int(10) unsigned       | YES  |     | NULL    |       |
| other_merge        | int(10) unsigned       | YES  |     | NULL    |       |
| pts_possible       | int(10) unsigned       | YES  |     | NULL    |       |
| altother_partpct   | int(10) unsigned       | YES  |     | NULL    |       |
| total_pct_org      | decimal(16,8) unsigned | YES  |     | NULL    |       |
| lowstat_pct        | decimal(16,8) unsigned | YES  |     | NULL    |       |
| lowstat_ltrgrade   | varchar(255)           | YES  |     | NULL    |       |
