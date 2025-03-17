Datenübernahme von HISinOne nach Moodle über Webservices und dem Plugin "externe Datenbank".

Der Zugriff auf die Myspoho-Webservices von Moodle Test erfolgt unter Linux mit diesem Bashscript: [/usr/local/bin/his](https://github.com/elearning-dshs-koeln/moodle41/blob/main/his)  
hierbei wird eine Datei request.xml erzeugt und an den Webservice von HISinOne gesendet. Als Antwort kommt eine Datei response.xml zurück.  
z.B. /usr/local/bin/his StudentService readStudentWithCoursesOfStudyByPersonId "personId:50095" würde dieses [request.xml](https://github.com/elearning-dshs-koeln/moodle41/blob/main/request.xml) erzeugen und man bekommt dieses [response.xml](https://github.com/elearning-dshs-koeln/moodle41/blob/main/response.xml) zurück aus welchen dann die erforderlichen Informationen bezogen werden. 
  
In unserem Moodle werden einige Kurse (Teamräume) mit Teilnehmern aus den Studiengängen gefüllt.
Zur Ermittlung der Studiengänge der Studierenden werden diese Webservices genutzt:
* AccountService findAccount
* StudentService findStudent
* CourseOfStudyService findCourseOfStudy
* StudentService findStudent61
* StudentService readStudentWithCoursesOfStudyByPersonId

Die semesterabhängigen Kurse mit deren Belegung liefern die folgenden Webservices von HISinOne:
* PlanelementService findPlanelementOfEvent
* PlanelementService readPlanelementOfEvent
* AppointmentSeriesService findAppointmentSeriesIds
* AppointmentSeriesService readAssignedInstructingLecturersForSeries
* ExamrelationService getAllExamrelationFromPlanelement

Die externe Datenbank selbst ist eine Mariadb mit den beiden Tabellen blgview (Kursbelegungstabelle) und vaview (semesterabhängige Kurse)
Die Tabellen besitzen diese Felder:
* vaview:id,kursname,dtxt
* blgview:id,kursname,dshs_id,role  
(kursname ist der Moodlekurzname des Kurses und  
dtxt der vollständige Kursname  
role ist die Rolle im Kurs hier editingteacher oder student)  
  
Der gesamten Prozess der Datenaufbereitung aus HISinOne für das Plugin "externe Datenbank" in Moodle wird täglich morgens durchgeführt und dauert aktuell ca. 20 Minuten für das aktuelle Semester.  
Im 2. Schritt werden dann die sql-Dateien für den Import in die externe Datenbank erzeugt und importiert.  
Nach der Aktualisierung der externen Datenbank wird die Synchronisation nach Moodle durch update der Tabelle mdl_task_scheduled mit der entsprechenden Zeit für den Task \enrol_database\task\sync_enrolments gestartet.  


