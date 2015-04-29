##License

The esdportal_str API is made available under the Open Database License: http://opendatacommons.org/licenses/odbl/1.0/. Any rights in individual contents of the database are licensed under the Database Contents License unless otherwise noted: http://opendatacommons.org/licenses/dbcl/1.0/. See more at http://opendatacommons.org/licenses/odbl/summary/.

| Field                      | Type                   | Null | Key | Default | Extra | Description                 |
|----------------------------|------------------------|------|-----|---------|-------|-----------------------------|
| bcode                      | int(10) unsigned       | NO   | PRI | 0       |       | Building Code               |
| schoolname                 | varchar(255)           | YES  |     | NULL    |       | School Name                 |
| total_ltrgrade             | varchar(255)           | YES  |     | NULL    |       | ESD Scorecard Letter Grade  |
| total_pts                  | decimal(16,8) unsigned | YES  |     | NULL    |       | Total Points out of 100     |
| prof_cat_points            | decimal(16,8) unsigned | YES  |     | NULL    |       | Proficiency Points out of 10 (average of 4 point scales) |
| growth_cat_points          | decimal(16,8) unsigned | YES  |     | NULL    |       | Growth Points out of 10 (average of 2 categories) |
| net5e_cat_pts              | decimal(16,8) unsigned | YES  |     | NULL    |       | 5E Points out of Ten        |
| pr2_math_pts               | decimal(16,8) unsigned | YES  |     | NULL    |       | Points out of 10 for Math Proficiency |
| frac_profmath              | decimal(16,8) unsigned | YES  |     | NULL    |       | Fraction of Math Exams that are Proficient |
| pr2_sci_pts                | decimal(16,8) unsigned | YES  |     | NULL    |       | Points out of 10 for Science Proficiency |
| frac_profscience           | decimal(16,8) unsigned | YES  |     | NULL    |       | Fraction of Science Exams that are Proficient |
| pr2_ss_pts                 | decimal(16,8) unsigned | YES  |     | NULL    |       | Points out of 10 for Social Studies Proficiency |
| frac_profsocstud           | decimal(16,8) unsigned | YES  |     | NULL    |       | Fraction of Social Studies Exams that are Proficient |
| pr2_ela_pts                | decimal(16,8) unsigned | YES  |     | NULL    |       | Points out of 10 for ELA Proficiency |
| frac_profela               | decimal(16,8) unsigned | YES  |     | NULL    |       | Fraction of Writing and Reading Exams that are Proficient |
| pts_progress_math          | decimal(16,8) unsigned | YES  |     | NULL    |       | Points out of 10 for Math Growth |
| mean_pctl_math             | decimal(16,8) unsigned | YES  |     | NULL    |       | Mean Student Percentile Growth in School for Students at Same Math Baseline MEAP Score |
| pts_progress_read          | decimal(16,8) unsigned | YES  |     | NULL    |       | Points out of 10 for Reading Growth |
| mean_pctl_reading          | decimal(16,8) unsigned | YES  |     | NULL    |       | Mean Student Percentile Growth in School for Students at Same Reading Baseline MEAP Score |
| net5e_pts                  | decimal(16,8) unsigned | YES  |     | NULL    |       | Points out of 10 for 5Essentials |
| net5e                      | decimal(16,8)          | YES  |     | NULL    |       | Net 5E Score                |