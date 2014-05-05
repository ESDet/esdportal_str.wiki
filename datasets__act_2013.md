| Field                 | Type                  | Null | Key | Default | Extra |
|-----------------------|-----------------------|------|-----|---------|-------|
| SchoolType            | varchar(255)          | YES  |     | NULL    |       |
| ISDCode               | mediumint(8) unsigned | NO   |     | 0       |       |
| ISDName               | varchar(255)          | YES  |     | NULL    |       |
| DistrictCode          | mediumint(8) unsigned | NO   |     | 0       |       |
| DistrictName          | varchar(255)          | YES  |     | NULL    |       |
| BuildingCode          | mediumint(8) unsigned | NO   | PRI | 0       |       |
| BuildingName          | varchar(255)          | YES  |     | NULL    |       |
| NumberTested          | mediumint(8) unsigned | NO   |     | 0       |       |
| allsubAverage         | float unsigned        | YES  |     | NULL    |       |
| allsubPercentMeeting  | mediumint(8) unsigned | YES  |     | 0       |       |
| readingAverage        | float unsigned        | YES  |     | NULL    |       |
| readingPercentMeeting | mediumint(8) unsigned | YES  |     | 0       |       |
| mathAverage           | float unsigned        | YES  |     | NULL    |       |
| mathPercentMeeting    | mediumint(8) unsigned | YES  |     | 0       |       |
| englishAverage        | float unsigned        | YES  |     | NULL    |       |
| englishPercentMeeting | mediumint(8) unsigned | YES  |     | 0       |       |
| scienceAverage        | float unsigned        | YES  |     | NULL    |       |
| sciencePercentMeeting | mediumint(8) unsigned | YES  |     | 0       |       |
| writingAverage        | float unsigned        | YES  |     | NULL    |       |