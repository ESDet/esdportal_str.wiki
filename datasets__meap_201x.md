## Source

http://michigan.gov/mde/0,1607,7-140-22709_31168_31530---,00.html

## License

This data is released by the State of Michigan as public domain.
## Note

The schema for the datasets meap_201x are the same for each year. The year indicates when the tests were taken, for example the meap_2013 dataset includes information for the 2013-14 school year since the MEAP tests were taken in the Fall of 2013 (as can be seen as the value of the 'SchoolYear' field).

## Schema

| Field                                | Type                  | Null | Key | Default | Extra |
|--------------------------------------|-----------------------|------|-----|---------|-------|
| SchoolYear                           | varchar(255)          | YES  |     | NULL    |       |
| ISDCode                              | tinyint(3) unsigned   | YES  |     | NULL    |       |
| ISDName                              | varchar(255)          | YES  |     | NULL    |       |
| DistrictCode                         | mediumint(8) unsigned | YES  |     | NULL    |       |
| DistrictName                         | varchar(255)          | YES  |     | NULL    |       |
| BuildingCode                         | mediumint(8) unsigned | NO   | PRI | 0       |       |
| BuildingName                         | int(11)               | YES  |     | NULL    |       |
| LOCALE_NAME                          | varchar(255)          | YES  |     | NULL    |       |
| TOTAL_ENROLLMENT                     | int(11)               | YES  |     | NULL    |       |
| MALE_ENROLLMENT                      | int(11)               | YES  |     | NULL    |       |
| FEMALE_ENROLLMENT                    | int(11)               | YES  |     | NULL    |       |
| AMERICAN_INDIAN_ENROLLMENT           | int(11)               | YES  |     | NULL    |       |
| ASIAN_ENROLLMENT                     | int(11)               | YES  |     | NULL    |       |
| AFRICAN_AMERICAN_ENROLLMENT          | int(11)               | YES  |     | NULL    |       |
| HISPANIC_ENROLLMENT                  | int(11)               | YES  |     | NULL    |       |
| HAWAIIAN_ENROLLMENT                  | int(11)               | YES  |     | NULL    |       |
| WHITE_ENROLLMENT                     | int(11)               | YES  |     | NULL    |       |
| TWO_OR_MORE_RACES_ENROLLMENT         | int(11)               | YES  |     | NULL    |       |
| KINDERGARTEN_ENROLLMENT              | int(11)               | YES  |     | NULL    |       |
| GRADE_1_ENROLLMENT                   | int(11)               | YES  |     | NULL    |       |
| GRADE_2_ENROLLMENT                   | int(11)               | YES  |     | NULL    |       |
| GRADE_3_ENROLLMENT                   | int(11)               | YES  |     | NULL    |       |
| GRADE_4_ENROLLMENT                   | int(11)               | YES  |     | NULL    |       |
| GRADE_5_ENROLLMENT                   | int(11)               | YES  |     | NULL    |       |
| GRADE_6_ENROLLMENT                   | int(11)               | YES  |     | NULL    |       |
| GRADE_7_ENROLLMENT                   | int(11)               | YES  |     | NULL    |       |
| GRADE_8_ENROLLMENT                   | int(11)               | YES  |     | NULL    |       |
| GRADE_9_ENROLLMENT                   | int(11)               | YES  |     | NULL    |       |
| GRADE_10_ENROLLMENT                  | int(11)               | YES  |     | NULL    |       |
| GRADE_11_ENROLLMENT                  | int(11)               | YES  |     | NULL    |       |
| GRADE_12_ENROLLMENT                  | int(11)               | YES  |     | NULL    |       |
| ECONOMIC_DISADVANTAGED_ENROLLMENT    | int(11)               | YES  |     | NULL    |       |
| SPECIAL_EDUCATION_ENROLLMENT         | int(11)               | YES  |     | NULL    |       |
| ENGLISH_LANGUAGE_LEARNERS_ENROLLMENT | int(11)               | YES  |     | NULL    |       |
| HOMELESS_ENROLLMENT                  | int(11)               | YES  |     | NULL    |       |
| MIGRANT_ENROLLMENT                   | int(11)               | YES  |     | NULL    |       |
| AYP_STATUS                           | int(11)               | YES  |     | NULL    |       |
| AYP_PHASE                            | int(11)               | YES  |     | NULL    |       |
| GRADE_3_MATH_TESTED                  | int(11)               | YES  |     | NULL    |       |
| GRADE_3_MATH_PROFICIENT              | int(11)               | YES  |     | NULL    |       |
| GRADE_3_MATH_AVG_SS                  | int(11)               | YES  |     | NULL    |       |
| GRADE_4_MATH_TESTED                  | int(11)               | YES  |     | NULL    |       |
| GRADE_4_MATH_PROFICIENT              | int(11)               | YES  |     | NULL    |       |
| GRADE_4_MATH_AVG_SS                  | int(11)               | YES  |     | NULL    |       |
| GRADE_5_MATH_TESTED                  | int(11)               | YES  |     | NULL    |       |
| GRADE_5_MATH_PROFICIENT              | int(11)               | YES  |     | NULL    |       |
| GRADE_5_MATH_AVG_SS                  | int(11)               | YES  |     | NULL    |       |
| GRADE_6_MATH_TESTED                  | int(11)               | YES  |     | NULL    |       |
| GRADE_6_MATH_PROFICIENT              | int(11)               | YES  |     | NULL    |       |
| GRADE_6_MATH_AVG_SS                  | int(11)               | YES  |     | NULL    |       |
| GRADE_7_MATH_TESTED                  | int(11)               | YES  |     | NULL    |       |
| GRADE_7_MATH_PROFICIENT              | int(11)               | YES  |     | NULL    |       |
| GRADE_7_MATH_AVG_SS                  | int(11)               | YES  |     | NULL    |       |
| GRADE_8_MATH_TESTED                  | int(11)               | YES  |     | NULL    |       |
| GRADE_8_MATH_PROFICIENT              | int(11)               | YES  |     | NULL    |       |
| GRADE_8_MATH_AVG_SS                  | int(11)               | YES  |     | NULL    |       |
| GRADE_3_READING_TESTED               | int(11)               | YES  |     | NULL    |       |
| GRADE_3_READING_PROFICIENT           | int(11)               | YES  |     | NULL    |       |
| GRADE_3_READING_AVG_SS               | int(11)               | YES  |     | NULL    |       |
| GRADE_4_READING_TESTED               | int(11)               | YES  |     | NULL    |       |
| GRADE_4_READING_PROFICIENT           | int(11)               | YES  |     | NULL    |       |
| GRADE_4_READING_AVG_SS               | int(11)               | YES  |     | NULL    |       |
| GRADE_5_READING_TESTED               | int(11)               | YES  |     | NULL    |       |
| GRADE_5_READING_PROFICIENT           | int(11)               | YES  |     | NULL    |       |
| GRADE_5_READING_AVG_SS               | int(11)               | YES  |     | NULL    |       |
| GRADE_6_READING_TESTED               | int(11)               | YES  |     | NULL    |       |
| GRADE_6_READING_PROFICIENT           | int(11)               | YES  |     | NULL    |       |
| GRADE_6_READING_AVG_SS               | int(11)               | YES  |     | NULL    |       |
| GRADE_7_READING_TESTED               | int(11)               | YES  |     | NULL    |       |
| GRADE_7_READING_PROFICIENT           | int(11)               | YES  |     | NULL    |       |
| GRADE_7_READING_AVG_SS               | int(11)               | YES  |     | NULL    |       |
| GRADE_8_READING_TESTED               | int(11)               | YES  |     | NULL    |       |
| GRADE_8_READING_PROFICIENT           | int(11)               | YES  |     | NULL    |       |
| GRADE_8_READING_AVG_SS               | int(11)               | YES  |     | NULL    |       |
| GRADE_5_SCIENCE_TESTED               | int(11)               | YES  |     | NULL    |       |
| GRADE_5_SCIENCE_PROFICIENT           | int(11)               | YES  |     | NULL    |       |
| GRADE_5_SCIENCE_AVG_SS               | int(11)               | YES  |     | NULL    |       |
| GRADE_8_SCIENCE_TESTED               | int(11)               | YES  |     | NULL    |       |
| GRADE_8_SCIENCE_PROFICIENT           | int(11)               | YES  |     | NULL    |       |
| GRADE_8_SCIENCE_AVG_SS               | int(11)               | YES  |     | NULL    |       |
| GRADE_6_SOCIAL_STUDIES_TESTED        | int(11)               | YES  |     | NULL    |       |
| GRADE_6_SOCIAL_STUDIES_PROFICIENT    | int(11)               | YES  |     | NULL    |       |
| GRADE_6_SOCIAL_STUDIES_AVG_SS        | int(11)               | YES  |     | NULL    |       |
| GRADE_9_SOCIAL_STUDIES_TESTED        | int(11)               | YES  |     | NULL    |       |
| GRADE_9_SOCIAL_STUDIES_PROFICIENT    | int(11)               | YES  |     | NULL    |       |
| GRADE_9_SOCIAL_STUDIES_AVG_SS        | int(11)               | YES  |     | NULL    |       |
| GRADE_11_MATH_TESTED                 | int(11)               | YES  |     | NULL    |       |
| GRADE_11_MATH_PROFICIENT             | int(11)               | YES  |     | NULL    |       |
| GRADE_11_MATH_AVG_SS                 | int(11)               | YES  |     | NULL    |       |
| GRADE_11_READING_TESTED              | int(11)               | YES  |     | NULL    |       |
| GRADE_11_READING_PROFICIENT          | int(11)               | YES  |     | NULL    |       |
| GRADE_11_READING_AVG_SS              | int(11)               | YES  |     | NULL    |       |
| GRADE_11_WRITING_TESTED              | int(11)               | YES  |     | NULL    |       |
| GRADE_11_WRITING_PROFICIENT          | int(11)               | YES  |     | NULL    |       |
| GRADE_11_WRITING_AVG_SS              | int(11)               | YES  |     | NULL    |       |
| GRADE_11_SCIENCE_TESTED              | int(11)               | YES  |     | NULL    |       |
| GRADE_11_SCIENCE_PROFICIENT          | int(11)               | YES  |     | NULL    |       |
| GRADE_11_SCIENCE_AVG_SS              | int(11)               | YES  |     | NULL    |       |
| GRADE_11_SOCIAL_STUDIES_TESTED       | int(11)               | YES  |     | NULL    |       |
| GRADE_11_SOCIAL_STUDIES_PROFICIENT   | int(11)               | YES  |     | NULL    |       |
| GRADE_11_SOCIAL_STUDIES_AVG_SS       | int(11)               | YES  |     | NULL    |       |
| GRADE_11_MATH_PERCENT_READY          | int(11)               | YES  |     | NULL    |       |
| GRADE_11_READING_PERCENT_READY       | int(11)               | YES  |     | NULL    |       |
| GRADE_11_SCIENCE_PERCENT_READY       | int(11)               | YES  |     | NULL    |       |
| GRADE_11_ENGLISH_PERCENT_READY       | int(11)               | YES  |     | NULL    |       |
| GRADE_11_ALL_SUBJECT_PERCENT_READY   | int(11)               | YES  |     | NULL    |       |
| COHORT_4_YEAR                        | int(11)               | YES  |     | NULL    |       |
| GRADUATION_RATE_4_YEAR               | int(11)               | YES  |     | NULL    |       |
| DROPOUT_RATE_4_YEAR                  | int(11)               | YES  |     | NULL    |       |
| GRADUATES_4_YEAR                     | int(11)               | YES  |     | NULL    |       |
| DROPOUTS_4_YEAR                      | int(11)               | YES  |     | NULL    |       |
| CONTINUING_4_YEAR                    | int(11)               | YES  |     | NULL    |       |
| OTHER_COMPLETER_4_YEAR               | int(11)               | YES  |     | NULL    |       |
| COHORT_5_YEAR                        | int(11)               | YES  |     | NULL    |       |
| GRADUATION_RATE_5_YEAR               | int(11)               | YES  |     | NULL    |       |
| DROPOUT_RATE_5_YEAR                  | int(11)               | YES  |     | NULL    |       |
| GRADUATES_5_YEAR                     | int(11)               | YES  |     | NULL    |       |
| DROPOUTS_5_YEAR                      | int(11)               | YES  |     | NULL    |       |
| CONTINUING_5_YEAR                    | int(11)               | YES  |     | NULL    |       |
| OTHER_COMPLETER_5_YEAR               | int(11)               | YES  |     | NULL    |       |
| COHORT_6_YEAR                        | int(11)               | YES  |     | NULL    |       |
| GRADUATION_RATE_6_YEAR               | int(11)               | YES  |     | NULL    |       |
| DROPOUT_RATE_6_YEAR                  | int(11)               | YES  |     | NULL    |       |
| GRADUATES_6_YEAR                     | int(11)               | YES  |     | NULL    |       |
| DROPOUTS_6_YEAR                      | int(11)               | YES  |     | NULL    |       |
| CONTINUING_6_YEAR                    | int(11)               | YES  |     | NULL    |       |
| OTHER_COMPLETER_6_YEAR               | int(11)               | YES  |     | NULL    |       |
| SORT_ORDER                           | int(11)               | YES  |     | NULL    |       |