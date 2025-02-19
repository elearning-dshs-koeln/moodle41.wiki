Datenübernahme von HISinOne nach Moodle über Webservices und dem Plugin "externe Datenbank".

Der Zugriff auf die Myspoho-Webservices von Moodle Test erfolgt unter Linux mit diesem Bashscript: [/usr/local/bin/his](https://github.com/elearning-dshs-koeln/moodle41/blob/main/his)  
folgende Webservices und Funktionen aus HISinOne werden dabei benutzt:  
(Zur Erstellung einer Übersetzungstabelle zwischen PersonId aus HIS und DSHS-ID für die externe Datenbank)
Die DSHS-ID ist an der DSHS das zentrale Merkmal für due Identifizierung der MItarbeiter/Studierenden
* AccountService findAccount
* StudentService findStudent

In unserem Moodle werden einige Kurse (Teamräume) mit Teilnehmern aus den Studiengängen gefüllt.
Zur Ermittlung der Studiengänge der Studierenden werden diese Webservices genutzt:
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
kursname ist der Moodlekurzname des Kurses und dtxt der vollständige Kursname  
Nach der Aktualisierung der externen Datenbank wird die Synchronisation nach Moodle durch update der Tabelle mdl_task_scheduled mit der entsprechenden Zeit für de Task \enrol_database\task\sync_enrolments gestartet.
