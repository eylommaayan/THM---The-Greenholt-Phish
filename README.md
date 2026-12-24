# THM---The-Greenholt-Phish
חדר אתגר זה (Challenge Room) מרכז את כלל המיומנויות והכלים שנלמדו במודול ניתוח הפישינג של מסלול SOC Level 1.

<img width="1893" height="523" alt="image" src="https://github.com/user-attachments/assets/752b7686-6a7c-42a5-a1bc-8c7e7cc337e1" />

## פרטי החדר
* **שם החדר:** The Greenholt Phish
* **מסלול:** SOC Level 1
* **מודול:** Phishing Analysis
* **רמת קושי:** Easy
* **כלים נדרשים:** Thunderbird Mail, טרמינל (`dig`, `whois`, `sha256sum`), דפדפן (IPinfo / MXToolbox / VirusTotal)
<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/3387aa08-9f19-46aa-b4fa-97ff12e076fa" />

---
## שלב 0: הכנת סביבת העבודה
1. הפעלתי את מכונת המעבדה (`Start Lab Machine`) והמתנתי לטעינת המסך המפוצל.
2. ניגשתי לשולחן העבודה ופתחתי את הקובץ `challenge.eml` באמצעות **Thunderbird Mail** (קליק ימני → `Open With Other Application` → `Thunderbird Mail`).
3. סקרתי את גוף ההודעה וזיהיתי נורות אזהרה ראשוניות: פנייה כללית לכתובת מייל במקום לשם פרטי, בקשה/טענה להעברה בנקאית וקובץ מצורף לא צפוי..


<img width="1817" height="807" alt="image" src="https://github.com/user-attachments/assets/89649f9f-57d2-4630-9a3d-ff7d8e8a18f4" />
<img width="1868" height="741" alt="image" src="https://github.com/user-attachments/assets/4107f5c4-88e6-4284-a9ef-cda2466bff2d" />


---

### שאלה 2: שם התצוגה של השולח (Display Name)
<img width="1653" height="555" alt="image" src="https://github.com/user-attachments/assets/ef8ae6cd-76df-4919-aab7-34801ed1711b" />


### שאלה 3: כתובת הדוא"ל של השולח (Sender's Email Address)
* **מה עושים:** קוראים את השורה השנייה תחת שדה `From`.
* **רמז:** זוהי כתובת הדוא"ל האמיתית שממנה נשלחה ההודעה (מתחילה ב-`info@`).

### שאלה 4: כתובת לתשובה (Reply-To Address)
* **מה עושים:** בודקים את שורת `Reply to` ממש מתחת לשדה הנמען (`To`).
* **רמז:** שים לב לכתובת שבתוך הסוגריים המשולשים `< >`. היא מחקה את כתובת השולח, אך יושבת על ספק דוא"ל חינמי (`mail.com`).

![כותרי ההודעה ב-Thunderbird](./images/02-email-headers.png)

---
שאלה 5: כתובת ה-IP המקורית (Originating IP)

1. פתחתי את קוד המקור של ההודעה ב-Thunderbird דרך התפריט `More` → `View Source` (או בקיצור `Ctrl + U`).

<img width="947" height="801" alt="image" src="https://github.com/user-attachments/assets/aef01d0a-0ca2-4be8-8efb-2a361a8cae03" />

2. גללתי מטה מתחת לבלוק הטקסט הארוך `X-YMailISG` עד שהגעתי אל כותרי ה-`Received:`.
<img width="930" height="682" alt="image" src="https://github.com/user-attachments/assets/22502feb-0d2d-4af1-ae45-8015294cfaaa" />

3. קראתי את שרשרת הכותרים מלמטה למעלה (בגלל שכל שרת מוסיף כותר מעל הקודם), ואיתרתי את כתובת ה-IP המקורית המופיעה בכותר ה-`Received` **התחתון ביותר** בתוך סוגריים מרובעים `[ ]`.
4. חילצתי את כתובת ה-IP המקורית שמצאתי: `192.119.71.157`.
<img width="976" height="722" alt="image" src="https://github.com/user-attachments/assets/2e25b3db-2f06-4543-94be-f4b1eb522c45" />






![כותרי Received בקוד המקור](./images/03-received-headers.png)

### שאלה 6: הבעלים של כתובת ה-IP (Organization / Owner)
* **מה עושים:** מריצים בטרמינל פקודת `whois <IP>` או מחפשים את כתובת ה-IP באתר **IPinfo** / **WHOIS**.
* **רמז:** חפש את שם הארגון או ספק האחסון (`OrgName` / שורת ה-ASN). שים לב להנחיית המערכת: אל תכלול נקודה (`.`) בסוף השם.

![בדיקת הבעלות על ה-IP ב-IPinfo או WHOIS](./images/04-ip-whois.png)

---


העתקתי את Ip לאתר whois
<img width="1075" height="837" alt="image" src="https://github.com/user-attachments/assets/b88b9318-3fc1-4d76-9ce8-906f63d4bd5f" />

התשובה היא HostPapa

## שלב 3: בדיקת רשומות אבטחת דוא"ל (SPF ו-DMARC)

את הדומיין לבדיקה מאתרים בחלק העליון של קוד המקור תחת הכותר `Return-Path`.

שאלה 7: רשומת SPF המלאה (בדיקת השרתים המורשים לשליחה)

בשלב זה בדקתי את רשומת ה-SPF (Sender Policy Framework) של דומיין השולח (mutawamarine.com) באמצעות האתר MXToolbox, כדי לבדוק אילו שרתים מורשים לשלוח מיילים בשם הדומיין ולהשוות אותם מול כתובת ה-IP המקורית שמצאתי קודם (192.119.71.157, השייכת ל-HostPapa / Hostwinds).

פתחתי את הכלי SuperTool באתר MXToolbox, לחצתי על החץ הקטן לצד כפתור ה-MX Lookup, בחרתי באפשרות SPF Record Lookup והרצתי את הבדיקה על הדומיין mutawamarine.com.
<img width="1277" height="643" alt="image" src="https://github.com/user-attachments/assets/bccc8950-5f5e-4c2d-9c37-4cdfc84f7ec5" />

קיבלתי את רשומת ה-SPF המלאה של הדומיין:
v=spf1 include:spf.protection.outlook.com -all

מתוך התוצאה הבנתי כי לפי מדיניות הדומיין, רק שרתים של מיקרוסופט (spf.protection.outlook.com) מורשים לשלוח מיילים מטעם mutawamarine.com, וכל שרת אחר אמור להיכשל (-all). העובדה שהמייל נשלח משרת אחסון חיצוני (HostPapa / Hostwinds) איששה שמדובר בזיוף (Spoofing) ובניסיון פישינג



שאלה 8: רשומת DMARC המלאה (בדיקת מדיניות הטיפול בהודעות שנכשלות באימות)

בשלב זה בדקתי את רשומת ה-DMARC (Domain-based Message Authentication, Reporting & Conformance) של דומיין השולח (mutawamarine.com) באמצעות האתר MXToolbox, כדי להבין איזו הנחיה הדומיין נותן לשרתי דואר מקבלים במקרה שהודעה נכשלת באימות SPF או DKIM.

באותו עמוד של SuperTool באתר MXToolbox, לחצתי על הטאב DMARC בסרגל העליון (או בחץ הקטן ליד כפתור החיפוש ובחרתי DMARC Lookup) והרצתי את הבדיקה על הדומיין mutawamarine.com.

קיבלתי את רשומת ה-DMARC המלאה של הדומיין:
v=DMARC1; p=quarantine; fo=1

מתוך התוצאה הבנתי את מדיניות האבטחה של הדומיין: תג p=quarantine מנחה שרתי דואר מקבלים להעביר להסגר (Quarantine / תיקיית ספאם) כל הודעה שנכשלת באימות, ותג fo=1 מורה לשלוח דוחות כישלון כאשר אחד ממנגנוני האימות (SPF או DKIM) נכשל.
<img width="956" height="467" alt="image" src="https://github.com/user-attachments/assets/ad0277e7-ab85-4bda-b3d7-a0b193988489" />

שאלה 9: שם הקובץ המצורף (Attachment Name)חזרתי לתצוגת ההודעה הרגילה בתוכנת Thunderbird Mail וגללתי אל סרגל הקבצים המצורפים בתחתית ההודעה.בחנתי את שם הקובץ המצורף המופיע לצד גודלו המשוער (400 KB) ושמתי לב לשימוש בשם ארוך ומבלבל המערבב את מספר האסמכתא של ההעברה עם המילה PDF, במטרה לגרום לו להיראות כמו קבלה לגיטימית על תשלום.   העתקתי את שם הקובץ המדויק כולל כל הקווים התחתונים, הסימן # והסיומת בסופו:
SWT_#09674321____PDF__.CAB   לאחר שאימתתי והזנתי את התשובה, המשכתי לשלב הבא — שמירת הקובץ בסביבת המעבדה המבודדת וחישוב חתימת ה-SHA256 שלו 
.



שאלה 10: חישוב חתימת SHA256 של הקובץ המצורף

חזרתי אל תצוגת ההודעה ב-Thunderbird, לחצתי על כפתור Save בסרגל הקבצים המצורפים בתחתית ושמרתי את הקובץ SWT_#09674321____PDF__.CAB על שולחן העבודה (Desktop) בתוך סביבת המעבדה המבודדת.

פתחתי את הטרמינל במכונת המעבדה והרצתי את הפקודה לחישוב חתימת ה-SHA256 של הקובץ:
sha256sum Desktop/SWT_#09674321____PDF__.CAB
(ניתן להקליד sha256sum Desktop/SWT וללחוץ על Tab להשלמה אוטומטית של השם הארוך).

קיבלתי את מחרוזת ה-Hash הייחודית של הקובץ:
2e91c533615a9bb8929ac4bb76707b2444597ce063d84a4b33525e25074fff3f

חישוב ה-Hash מאפשר לבדוק את הקובץ באתר VirusTotal מבלי לפתוח או להעלות קובץ שעלול להיות זדוני. לאחר שהזנתי ואימתתי את התשובה, המשכתי לשלב הבא
— בדיקת גודל הקובץ וסוגו האמיתי ב
-VirusTotal

<img width="1845" height="568" alt="image" src="https://github.com/user-attachments/assets/c61733b6-32c6-4291-9dad-7724ab58deb3" />

<img width="1137" height="390" alt="image" src="https://github.com/user-attachments/assets/7c6ee072-f68d-4f99-8f62-0690609dd2db" />


## סיכום ומסקנות החקירה

הצלבת כל הממצאים מצביעה בבירור על ניסיון פישינג עסקי:

* **זיוף זהות:** שם תצוגה מתחזה וכתובת `Reply-To` המפנה לספק דוא"ל חינמי.
* **תשתית לא מורשית:** כתובת IP מקורית השייכת לספק אחסון (Hosting) שאינו מאושר ברשומת ה-SPF של הדומיין.
* **קובץ מצורף זדוני ומסווה:** שם קובץ וסיומת מטעה המסתירים פורמט ארכיון אחר, שמזוהה כזדוני על ידי רוב מנועי האבטחה ב-VirusTotal.


להלן טבלה מסודרת המסכמת את כל שלבי החקירה, הכלים והממצאים בחדר **The Greenholt Phish**, מוכנה להדבקה ישירה ב-`README.md` שלך ב-GitHub:

| שלב | כלי / פעולה | ממצא (Artifact) | משמעות / דגל אדום |
| --- | --- | --- | --- |
| **1. מטרות ומתודולוגיה** | Thunderbird Mail (סביבה מבודדת) | פתיחת `challenge.eml` | חקירת דוא"ל חשוד ממנהל מכירות ללא סיכון הסביבה |
| **2. תצוגה ראשונית** | בדיקת כותרים וגוף ההודעה | אסמכתא: `09674321`<br>

<br>שם תצוגה: `Mr. James Jackson`<br>

<br>שולח (`From`): `info@mutawamarine.com`<br>

<br>תשובה (`Reply-To`): `info.mutawamarine@mail.com` | **זיוף זהות:** פנייה כללית והפניית תשובות לספק דוא"ל חינמי (`mail.com`) |
| **3. איתור מקור ההודעה** | `View Source` (`Ctrl+U`) + `WHOIS` (מהמחשב האישי) | כתובת IP מקורית: `192.119.71.157`<br>

<br>בעלים: `HostPapa` (לשעבר `Hostwinds LLC`) | **תשתית חשודה:** המייל נשלח משרת אחסון ציבורי שאינו שרת דואר ארגוני |
| **4. אימות אבטחת דומיין** | MXToolbox (`SPF` & `DMARC`) | **SPF:** `v=spf1 include:spf.protection.outlook.com -all`<br>

<br>**DMARC:** `v=DMARC1; p=quarantine; fo=1` | **הוכחת זיוף (Spoofing):** רק שרתי מיקרוסופט מורשים לשלוח; כל שרת אחר נכשל ומועבר להסגר |
| **5. ניתוח הקובץ המצורף** | `sha256sum` בטרמינל + VirusTotal | שם: `SWT_#09674321____PDF__.CAB`<br>

<br>Hash: `2e91c533615a9bb8929ac4bb76707b2444597ce063d84a4b33525e25074fff3f`<br>

<br>גודל: `400.26 KB` | **נוזקה מוסווית:** סיומת `.CAB` מטעה המסתירה ארכיון `RAR` שמזוהה כזדוני ב-VirusTotal |
| **6. הכרעת SOC** | הצלבת כלל הממצאים | ניסיון פישינג עסקי ונוזקה | זיוף זהות + תשתית לא מורשית ב-SPF + קובץ מצורף זדוני ומסווה |
```

