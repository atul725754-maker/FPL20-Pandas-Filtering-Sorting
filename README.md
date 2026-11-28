# FPL20: Pandas Filtering and Sorting

Program file: `FPL20.py`

A student is eligible when marks >= 60 and attendance >= 75. Eligible students are sorted by marks (descending), and by name (alphabetical) when marks are tied.

## Sample 1: Eligible students

**Input**
```
5
Amit 85 90
Riya 72 80
Karan 55 95
Neha 90 70
Sana 65 78
```

**Output**
```
Name  Marks  Attendance
Amit     85          90
Riya     72          80
Sana     65          78
Total Eligible: 3
```

## Sample 2: No eligible students

**Input**
```
3
Arjun 50 90
Meera 80 60
Zoya 59 74
```

**Output**
```
No Eligible Students
```

## Sample 3: Tied marks

**Input**
```
4
Zara 80 85
Aman 80 90
Bella 80 75
Chirag 70 80
```

**Output**
```
  Name  Marks  Attendance
  Aman     80          90
 Bella     80          75
  Zara     80          85
Chirag     70          80
Total Eligible: 4
```
