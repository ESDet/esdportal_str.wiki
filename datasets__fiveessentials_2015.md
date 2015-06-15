```
mysql> describe fiveessentials_2015;
+---------------------------+-----------------------+------+-----+---------+-------+
| Field                     | Type                  | Null | Key | Default | Extra |
+---------------------------+-----------------------+------+-----+---------+-------+
| School_Name               | varchar(255)          | YES  |     | NULL    |       |
| Report_School_Id          | int(11)               | YES  |     | NULL    |       |
| State_Schl_Id             | mediumint(8) unsigned | NO   | PRI | 0       |       |
| School_Level              | int(11)               | YES  |     | NULL    |       |
| View_Elem_Student_Reports | int(11)               | YES  |     | NULL    |       |
| View_High_Student_Reports | int(11)               | YES  |     | NULL    |       |
| View_Elem_Teacher_Reports | int(11)               | YES  |     | NULL    |       |
| View_High_Teacher_Reports | int(11)               | YES  |     | NULL    |       |
| Student_Response_Rate     | float(8,2) unsigned   | YES  |     | NULL    |       |
| Teacher_Response_Rate     | float(8,2) unsigned   | YES  |     | NULL    |       |
| Parent_Response_Rate      | float(8,2) unsigned   | YES  |     | NULL    |       |
| Student_Invalid_Rate      | float(8,2) unsigned   | YES  |     | NULL    |       |
| Teacher_Invalid_Rate      | float(8,2) unsigned   | YES  |     | NULL    |       |
| Student_N                 | int(11)               | YES  |     | NULL    |       |
| Teacher_N                 | int(11)               | YES  |     | NULL    |       |
| engg                      | int(11)               | YES  |     | NULL    |       |
| engl                      | int(11)               | YES  |     | NULL    |       |
| grit                      | int(11)               | YES  |     | NULL    |       |
| humr                      | int(11)               | YES  |     | NULL    |       |
| math                      | int(11)               | YES  |     | NULL    |       |
| perc                      | int(11)               | YES  |     | NULL    |       |
| pres                      | int(11)               | YES  |     | NULL    |       |
| pssm                      | int(11)               | YES  |     | NULL    |       |
| rigr                      | int(11)               | YES  |     | NULL    |       |
| safe                      | int(11)               | YES  |     | NULL    |       |
| ssaf                      | int(11)               | YES  |     | NULL    |       |
| trts                      | int(11)               | YES  |     | NULL    |       |
| acno                      | int(11)               | YES  |     | NULL    |       |
| cdis                      | int(11)               | YES  |     | NULL    |       |
| colb                      | int(11)               | YES  |     | NULL    |       |
| colr                      | int(11)               | YES  |     | NULL    |       |
| futr                      | int(11)               | YES  |     | NULL    |       |
| inf3                      | int(11)               | YES  |     | NULL    |       |
| innv                      | int(11)               | YES  |     | NULL    |       |
| ins2                      | int(11)               | YES  |     | NULL    |       |
| pgmc                      | int(11)               | YES  |     | NULL    |       |
| pnfl                      | int(11)               | YES  |     | NULL    |       |
| prt4                      | int(11)               | YES  |     | NULL    |       |
| prti                      | int(11)               | YES  |     | NULL    |       |
| qpd2                      | int(11)               | YES  |     | NULL    |       |
| refd                      | int(11)               | YES  |     | NULL    |       |
| scmt                      | int(11)               | YES  |     | NULL    |       |
| sdis                      | int(11)               | YES  |     | NULL    |       |
| slap                      | int(11)               | YES  |     | NULL    |       |
| socz                      | int(11)               | YES  |     | NULL    |       |
| trpa                      | int(11)               | YES  |     | NULL    |       |
| trpr                      | int(11)               | YES  |     | NULL    |       |
| trte                      | int(11)               | YES  |     | NULL    |       |
| tsaf                      | int(11)               | YES  |     | NULL    |       |
| uexp                      | int(11)               | YES  |     | NULL    |       |
| Category5E                | int(11)               | YES  |     | NULL    |       |
| Net5e                     | int(11)               | YES  |     | NULL    |       |
| E_Ldr                     | int(11)               | YES  |     | NULL    |       |
| E_Tch                     | int(11)               | YES  |     | NULL    |       |
| E_Fam                     | int(11)               | YES  |     | NULL    |       |
| E_Env                     | int(11)               | YES  |     | NULL    |       |
| E_Ins                     | int(11)               | YES  |     | NULL    |       |
| Location                  | varchar(255)          | YES  |     | NULL    |       |
+---------------------------+-----------------------+------+-----+---------+-------+
58 rows in set (0.00 sec)
```