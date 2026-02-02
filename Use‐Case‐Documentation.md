## System Actors


## Use-Case UML

```mermaid
flowchart LR
    %% ==================== ADMIN SECTION ====================
    subgraph Admin_Section[" "]
        direction LR
        A((Admin))
    end

    subgraph Admin_UseCases["תרחישי שימוש - Admin"]
        UC_A1(["ניהול אירועים"])
        UC_A2(["צפייה בהצעות התנדבות למחלימות"])
        UC_A3(["הרשמה תוכן של מרכז"])
        UC_A4(["עליית מוטב במערכת"])
        UC_A5(["שליחת ש.ט חדש מקוון למתנדב משלים"])
        UC_A6(["ביקורת שני מנהלי תוכן נגמרה"])
        UC_A7(["צפייה בתורים וזימון בהם"])
        UC_A8(["ניהול גאליה והשאלת תמי לתמי"])
        UC_A9(["ניהול מתנדבים"])
        UC_A10(["ניהול טייטל תוכן"])
        UC_A11(["ניהול טופס רשימתי"])
    end

    subgraph Secondary_Actors[" "]
        S1((Monday.com))
        S2((Web DB))
        S3((WhatsApp API))
        S4((External Payment System))
    end

    %% Admin Connections
    A --- UC_A1
    A --- UC_A2
    A --- UC_A3
    A --- UC_A4
    A --- UC_A5
    A --- UC_A6
    A --- UC_A7
    A --- UC_A8
    A --- UC_A9
    A --- UC_A10
    A --- UC_A11
    UC_A1 --- S1
    UC_A5 --- S2

    %% ==================== מחלימה SECTION ====================
    subgraph Patient_Section[" "]
        direction LR
        P((מחלימה))
    end

    subgraph Patient_UseCases["תרחישי שימוש - מחלימה"]
        UC_P1(["הרשמה"])
        UC_P2(["התחברות"])
        UC_P3(["צפייה באירועים"])
        UC_P4(["הרשמה לאירועים"])
        UC_P5(["תמיכה ויד"])
        UC_P6(["הזמנת תורים"])
        UC_P7(["התעניינות במשרתות"])
        UC_P8(["קבלת עדכונים וחדשות"])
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
    UC_P1 --- S3
    UC_P8 --- S3

    %% ==================== מתנדב/ת SECTION ====================
    subgraph Volunteer_Section[" "]
        direction LR
        V((מתנדב/ת))
    end

    subgraph Volunteer_UseCases["תרחישי שימוש - מתנדב/ת"]
        UC_V1(["מילוי שעות התנדבות"])
        UC_V2(["עליית שעות לסיימת"])
        UC_V3(["איתותם דרך מינים ותחום"])
    end



    %% Volunteer Connections
    V --- UC_V1
    V --- UC_V2
    V --- UC_V3
    UC_V1 --- S5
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