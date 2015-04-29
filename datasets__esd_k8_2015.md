##License

The esdportal_str API is made available under the Open Database License: http://opendatacommons.org/licenses/odbl/1.0/. Any rights in individual contents of the database are licensed under the Database Contents License unless otherwise noted: http://opendatacommons.org/licenses/dbcl/1.0/. See more at http://opendatacommons.org/licenses/odbl/summary/.

| Field                      | Type                   | Null | Key | Default | Extra |
|----------------------------|------------------------|------|-----|---------|-------|
| bcode                      | int(10) unsigned       | NO   | PRI | 0       |       |
| schoolname                 | varchar(255)           | YES  |     | NULL    |       |
| total_ltrgrade             | varchar(255)           | YES  |     | NULL    |       |
| total_pts                  | decimal(16,8) unsigned | YES  |     | NULL    |       |
| prof_cat_points            | decimal(16,8) unsigned | YES  |     | NULL    |       |
| growth_cat_points          | decimal(16,8) unsigned | YES  |     | NULL    |       |
| net5e_cat_pts              | decimal(16,8) unsigned | YES  |     | NULL    |       |
| pr2_math_pts               | decimal(16,8) unsigned | YES  |     | NULL    |       |
| frac_profmath              | decimal(16,8) unsigned | YES  |     | NULL    |       |
| pr2_sci_pts                | decimal(16,8) unsigned | YES  |     | NULL    |       |
| frac_profscience           | decimal(16,8) unsigned | YES  |     | NULL    |       |
| pr2_ss_pts                 | decimal(16,8) unsigned | YES  |     | NULL    |       |
| frac_profsocstud           | decimal(16,8) unsigned | YES  |     | NULL    |       |
| pr2_ela_pts                | decimal(16,8) unsigned | YES  |     | NULL    |       |
| frac_profela               | decimal(16,8) unsigned | YES  |     | NULL    |       |
| pts_progress_math          | decimal(16,8) unsigned | YES  |     | NULL    |       |
| mean_pctl_math             | decimal(16,8) unsigned | YES  |     | NULL    |       |
| pts_progress_read          | decimal(16,8) unsigned | YES  |     | NULL    |       |
| mean_pctl_reading          | decimal(16,8) unsigned | YES  |     | NULL    |       |
| net5e_pts                  | decimal(16,8) unsigned | YES  |     | NULL    |       |
| net5e                      | decimal(16,8)          | YES  |     | NULL    |       |