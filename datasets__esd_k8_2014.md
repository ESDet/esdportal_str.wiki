##License

The esdportal_str API is made available under the Open Database License: http://opendatacommons.org/licenses/odbl/1.0/. Any rights in individual contents of the database are licensed under the Database Contents License unless otherwise noted: http://opendatacommons.org/licenses/dbcl/1.0/. See more at http://opendatacommons.org/licenses/odbl/summary/.

| Field                      | Type                   | Null | Key | Default | Extra |
|----------------------------|------------------------|------|-----|---------|-------|
| buildingcode               | int(10) unsigned       | NO   | PRI | 0       |       |
| buildingname               | varchar(255)           | YES  |     | NULL    |       |
| SchoolCategory             | varchar(255)           | YES  |     | NULL    |       |
| total_pct                  | decimal(16,8) unsigned | YES  |     | NULL    |       |
| total_ltrgrade             | varchar(255)           | YES  |     | NULL    |       |
| status_pct                 | decimal(16,8) unsigned | YES  |     | NULL    |       |
| status_ltrgrade            | varchar(255)           | YES  |     | NULL    |       |
| progress_pct               | decimal(16,8) unsigned | YES  |     | NULL    |       |
| progress_ltrgrade          | varchar(255)           | YES  |     | NULL    |       |
| culture_pct                | decimal(16,8) unsigned | YES  |     | NULL    |       |
| culture_ltrgrade           | varchar(255)           | YES  |     | NULL    |       |
| status_partpct             | decimal(16,8) unsigned | YES  |     | NULL    |       |
| progress_partpct           | decimal(16,8) unsigned | YES  |     | NULL    |       |
| culture_partpct            | decimal(16,8) unsigned | YES  |     | NULL    |       |
| other_partpct              | decimal(16,8) unsigned | YES  |     | NULL    |       |
| esd_schid                  | varchar(255)           | YES  |     | NULL    |       |
| multicampus                | tinyint(3) unsigned    | YES  |     | NULL    |       |
| pr2_math                   | decimal(16,8) unsigned | YES  |     | NULL    |       |
| pr2_math_pts               | int(10) unsigned       | YES  |     | NULL    |       |
| pr2_math_ptsps             | int(10) unsigned       | YES  |     | NULL    |       |
| pr2_ela                    | decimal(16,8) unsigned | YES  |     | NULL    |       |
| pr2_ela_pts                | int(10) unsigned       | YES  |     | NULL    |       |
| pr2_ela_ptsps              | int(10) unsigned       | YES  |     | NULL    |       |
| pr2_other                  | decimal(16,8) unsigned | YES  |     | NULL    |       |
| pr2_other_pts              | int(10) unsigned       | YES  |     | NULL    |       |
| pr2_other_ptsps            | int(10) unsigned       | YES  |     | NULL    |       |
| pts_status                 | int(10) unsigned       | YES  |     | NULL    |       |
| ptspos_status              | int(10) unsigned       | YES  |     | NULL    |       |
| bench_comp                 | decimal(16,8) unsigned | YES  |     | NULL    |       |
| bench_comp_pts             | int(10) unsigned       | YES  |     | NULL    |       |
| bench_comp_ptsps           | int(10) unsigned       | YES  |     | NULL    |       |
| plc_comp                   | decimal(16,8) unsigned | YES  |     | NULL    |       |
| plc_comp_pts               | int(10) unsigned       | YES  |     | NULL    |       |
| plc_comp_ptsps             | int(10) unsigned       | YES  |     | NULL    |       |
| pts_progress               | int(10) unsigned       | YES  |     | NULL    |       |
| ptspos_progress            | int(10) unsigned       | YES  |     | NULL    |       |
| site_s                     | decimal(16,8) unsigned | YES  |     | NULL    |       |
| site_s_pts                 | int(10) unsigned       | YES  |     | NULL    |       |
| site_s_ptsps               | int(10) unsigned       | YES  |     | NULL    |       |
| net5e                      | int(11)                | YES  |     | NULL    |       |
| net5e_pts                  | int(10) unsigned       | YES  |     | NULL    |       |
| net5e_ptsps                | int(10) unsigned       | YES  |     | NULL    |       |
| five_e_grwth               | decimal(16,8)          | YES  |     | NULL    |       |
| five_e_grwth_pts           | int(10) unsigned       | YES  |     | NULL    |       |
| five_e_grwth_ptsps         | int(10) unsigned       | YES  |     | NULL    |       |
| pts_culture                | int(10) unsigned       | YES  |     | NULL    |       |
| ptspos_culture             | int(10) unsigned       | YES  |     | NULL    |       |
| studchrs                   | decimal(16,8) unsigned | YES  |     | NULL    |       |
| studchrs_pts               | int(10) unsigned       | YES  |     | NULL    |       |
| pts_other                  | int(10) unsigned       | YES  |     | NULL    |       |
| pts_possible               | int(10) unsigned       | YES  |     | NULL    |       |
| altother_partpct           | int(10) unsigned       | YES  |     | NULL    |       |
| total_pct_org              | decimal(16,8) unsigned | YES  |     | NULL    |       |
| lowstat_pct                | decimal(16,8) unsigned | YES  |     | NULL    |       |
| lowstat_ltrgrade           | varchar(255)           | YES  |     | NULL    |       |
|----------------------------|------------------------|------|-----|---------|-------|