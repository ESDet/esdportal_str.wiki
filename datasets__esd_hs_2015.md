##License

The esdportal_str API is made available under the Open Database License: http://opendatacommons.org/licenses/odbl/1.0/. Any rights in individual contents of the database are licensed under the Database Contents License unless otherwise noted: http://opendatacommons.org/licenses/dbcl/1.0/. See more at http://opendatacommons.org/licenses/odbl/summary/.

| Field                      | Type                   | Null | Key | Default | Extra | Description                 |
|----------------------------|------------------------|------|-----|---------|-------|-----------------------------|
| bcode                      | int(10) unsigned       | NO   | PRI | 0       |       | Building Code               |
| schoolname                 | varchar(255)           | YES  |     | NULL    |       | School Name                 |   
| total_ltrgrade             | varchar(255)           | YES  |     | NULL    |       | ESD Scorecard Letter Grade  |
| total_pts                  | decimal(16,8) unsigned | YES  |     | NULL    |       | Total Points out of 100     |
| cr_cat_pts                 | decimal(16,8) unsigned | YES  |     | NULL    |       | College Ready Category Points out of 10 |
| adj_act_cat_pts            | decimal(16,8) unsigned | YES  |     | NULL    |       | Adjusted ACT Category Points out of 10 |
| gradrate_cat_pts           | decimal(16,8) unsigned | YES  |     | NULL    |       | Graduation Rate Category Points out of 10 |
| col_cat_pts                | decimal(16,8) unsigned | YES  |     | NULL    |       | College Success Category Points out of 10 |
| net5e_cat_pts              | decimal(16,8) unsigned | YES  |     | NULL    |       | 5Essentials Category Points out of 10 |
| math_cr_pts                | decimal(16,8) unsigned | YES  |     | NULL    |       | Points out of 10 for Math ACT College Readiness |
| actmathcr                  | decimal(16,8) unsigned | YES  |     | NULL    |       | ACT Math >= 22              |
| read_cr_pts                | decimal(16,8) unsigned | YES  |     | NULL    |       | Points out of 10 for Reading ACT College Readiness |
| actreadingcr               | decimal(16,8) unsigned | YES  |     | NULL    |       | ACT Reading >= 22           |
| sci_cr_pts                 | decimal(16,8) unsigned | YES  |     | NULL    |       | Points out of 10 for Science ACT College Readiness |
| ctsciencecr                | decimal(16,8) unsigned | YES  |     | NULL    |       | ACT Science >= 23           |
| eng_cr_pts                 | decimal(16,8) unsigned | YES  |     | NULL    |       | Points out of 10 for English ACT College Readiness |
| actenglishcr               | decimal(16,8) unsigned | YES  |     | NULL    |       | ACT English >= 18           |
| adj_math_pts               | decimal(16,8) unsigned | YES  |     | NULL    |       | Points out of 10 for ACT Math  Above Predicted |
| adj_actmath                | decimal(16,8)          | YES  |     | NULL    |       | Adjusted ACT Math Score     |
| adj_read_pts               | decimal(16,8) unsigned | YES  |     | NULL    |       | Points out of 10 for ACT Reading  Above Predicted |
| adj_actreading             | decimal(16,8)          | YES  |     | NULL    |       | Adjusted ACT Reading Score  |
| adj_sci_pts                | decimal(16,8) unsigned | YES  |     | NULL    |       | Points out of 10 for ACT Science Above Predicted |
| adj_actscience             | decimal(16,8)          | YES  |     | NULL    |       | Adjusted ACT Science Score  |
| adj_eng_pts                | decimal(16,8) unsigned | YES  |     | NULL    |       | Points out of 10 for ACT English Above Predicted |
| adj_actenglish             | decimal(16,8)          | YES  |     | NULL    |       | Adjusted ACT English Score  |
| gradrate_4yr_pts           | decimal(16,8) unsigned | YES  |     | NULL    |       | Points out of 10 for 4-year graduation rate |
| cepi_pct_grad4             | decimal(16,8) unsigned | YES  |     | NULL    |       | 4-Year HS Grad Rate (CEPI)  |
| gradrate_5yr_pts           | decimal(16,8) unsigned | YES  |     | NULL    |       | Points out of 10 for 5-year graduation rate |
| cepi_pct_grad5             | decimal(16,8) unsigned | YES  |     | NULL    |       | 5-Year HS Grad Rate (CEPI)  |
| col_enr_pts                | decimal(16,8) unsigned | YES  |     | NULL    |       | Points out of 10 for College Enrollment |
| cepi_uncond_enroll_5yr_mme | decimal(16,8) unsigned | YES  |     | NULL    |       | 5-Year Unconditional College Enrollment Among MME Takers (CEPI-G12 School) |
| col_persist_pts            | decimal(16,8) unsigned | YES  |     | NULL    |       | Points out of 10 for College Persistence |
| cepi_cond_coll_persist     | decimal(16,8) unsigned | YES  |     | NULL    |       | College Persistence Conditional on College Enrollment (CEPI-G12 School) |
| fouryr_col_enr_pts         | decimal(16,8) unsigned | YES  |     | NULL    |       | Points out of 10 for 4-Year College Enrollment | 
| cepi_uncond_enroll_4yr_mme | decimal(16,8) unsigned | YES  |     | NULL    |       | 4-Year Unconditional College Enrollment Among MME Takers (CEPI-G12 School) | 
| net5e_pts                  | decimal(16,8)          | YES  |     | NULL    |       | Points out of 10 for 5 Essentials |
| net5e                      | decimal(16,8)          | YES  |     | NULL    |       | Net 5Essentials Score       |