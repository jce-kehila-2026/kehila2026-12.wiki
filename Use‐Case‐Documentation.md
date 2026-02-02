## System Actors


## Use-Case UML

```mermaid
flowchart LR
    %% מחלימה Actor (Right side - Top)
    subgraph Patient_Actor[" "]
        P((מחלימה))
    end

    %% מחלימה Use Cases
    subgraph Patient_UseCases["תרחישי שימוש - מחלימה"]
        UC_P1["ניהול אירועים"]
        UC_P2["צפייה בהצעות התנדבות למחלימות"]
        UC_P3["הרשמה תוכן של מרכז"]
        UC_P4["עליית מוטב במערכת"]
        UC_P5["שליחה ש.ט. חדש מקוון למתנדב משלים"]
        UC_P6["ביקורת שני מנהלי תוכן נגמרה"]
        UC_P7["צפייה בתורים וזימון בהם"]
        UC_P8["ניהול גאליה והשאלת תמי לתמי"]
        UC_P9["ניהול מתנדבים"]
        UC_P10["ניהול טייטל תוכן"]
        UC_P11["ניהול טופס רשימתי"]
    end

    %% Admin Actor (Middle)
    subgraph Admin_Actor[" "]
        A((Admin))
    end

    %% Admin/General Use Cases
    subgraph General_UseCases["תרחישי שימוש - כללי"]
        UC_G1["הרשמה"]
        UC_G2["התחברות"]
        UC_G3["צפייה באירועים"]
        UC_G4["הרשמה לאירועים"]
        UC_G5["תמיכה ויד"]
        UC_G6["הזמנת תורים"]
        UC_G7["התעניינות במשרתות"]
        UC_G8["קבלת עדכונים וחדשות"]
    end

    %% מתנדב/ת Actor (Bottom)
    subgraph Volunteer_Actor[" "]
        V((מתנדב/ת))
    end

    %% Volunteer Use Cases
    subgraph Volunteer_UseCases["תרחישי שימוש - מתנדב/ת"]
        UC_V1["מילוי שעות תתנדבות"]
        UC_V2["עליית שעות לסיימת"]
        UC_V3["איתותם דרך מינים ותחום"]
    end

    %% Patient Connections
    P --- UC_P1
    P --- UC_P2
    P --- UC_P3
    P --- UC_P4
    P --- UC_P5
    P --- UC_P6
    P --- UC_P7
    P --- UC_P8
    P --- UC_P9
    P --- UC_P10
    P --- UC_P11

    %% Admin Connections
    A --- UC_G1
    A --- UC_G2
    A --- UC_G3
    A --- UC_G4
    A --- UC_G5
    A --- UC_G6
    A --- UC_G7
    A --- UC_G8

    %% Volunteer Connections
    V --- UC_V1
    V --- UC_V2
    V --- UC_V3
```

---

# Use-Case Templates

## Global Use Case: ......
**Name:** 
**Brief Description:**

**Actors:** 
**Preconditions:**
-
**Basic Flow:**


**Exception Flows:**

**Postconditions:**
## User Use cases: