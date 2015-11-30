**Περιγραφή**

To plugin Moodle Courses View προσθέτει τη δυνατότητα προβολής μαθημάτων και κατηγοριών από το Moodle στο Wordpress. Αυτή η λειτουργία προσφέρεται τόσο μέσω ενός widget όσο και ενός shortcode. 

Μπορείτε να το κατεβάσετε από το αποθετήριο: https://github.com/eellak/wp-moodle-lessons-api/tree/master/moodle-courses-view
 
**Εγκατάσταση**
* Ενεργοποιήστε τα web services στο Moodle
* Συνδεθείτε ώς moodle administrator και πηγαίνετε στη σελίδα διαχείρισης
* Ενεργοποιήστε τα web services (/admin/search.php?query=enablewebservices)
* Από την ενότητα plugins, επιλέξτε Web services
* Manage protocols
* Activate REST protocol
* Δημιουργήστε ένα καινούριο web service από την ενότητα Plugins -> Web services -> External services:
* Επιλέξτε: Can download files
* Επίσης προσθέστε τις ακόλουθες λειτουργίες στο service:
* * core_course_get_contents
* * core_course_get_courses
* * core_course_get_categories
* * core_enrol_get_enrolled_users_with_capability
* Μετά τη δημιουργία του service, απαιτούνται οι τα παρακάτω δικαιώματα από το χρήστη για τη χρήση του service:
* * webservice/rest:use
* * moodle/course:update
* * moodle/course:viewhiddencourses
* * moodle/course:view
* * moodle/category:viewhiddencategories
* * moodle/course:viewparticipants
* * moodle/role:review
* Δημιουργήστε ένα λογαριασμό χρήστη όπου το wordpress site θα συνδέεται με το moodle site επιστρέφει τα δεδομένα μέσω του service
* Ορίστε ένα νέο ρόλο χρηστών. Users -> Permissions -> Define role. Θα πρέπει να έχει τα δικαιώματα που προαναφέρθηκαν για να μπορεί να κάνει χρήση του service.
* Ορίστε το νέο ρόλο στους νέους χρήστες -> Permissions -> Assign system roles
* Ορίστε το χρήστη που δημιουργήσατε στους  εξουδιοδοτημένους χρήστες του service από το Plugins -> Web services -> External services -> Authorised users of new service : add new user (! Επίσης αφήστε το any missing capabilities)
* Δημιουργήστε νέο token για το χρήστη του web service από το μενού Plugins --> Manage services --> Manage tokens και αντιγράψτε το token που δημιουργήθηκε για το plugin.

**Εγκατάσταση Plugin**

Κατεβάστε και αποσυμπιέστε το Moodle Courses View plugin στον κατάλογο των plugins του wordpress. Ενεργοποιήστε το και περάσετε τις σχετικές ρυθμίσεις στα πεδία της φόρμας. Οι ρυθίσεις που θα εισάγετε είναι οι ακόλουθες:
* Το moodle site που θα φιλοξενήσει το web service
* Το path του service (/webservice/rest/server.php)
* Το token που δημιουργήθηκε για το χρήστη του web service στο moodle site
* Το category view path του moodle site
* Το category id που αντιστοιχεί το category view path του moodle site
* Το course view path του moodle site
* Το course id που αντιστοιχεί στο category view path του moodle site
* Το user view path του moodle site
* Το user id parameter που αντιστοιχεί στο category view path του moodle site
 
**Ενεργοποιήστε τις δυνατότητες του Moodle Courses View plugin στο WP site σας**
**Προσθέστε το MooCView widget**

Μπορείτε σε οποιαδήποτε widget area να ενεργοποιήσετε το Moodle Courses View widget
Ορίστε τον τίτλο του widget που επιθμείτε

Επιλέξτε μία από τις τρεις επιλογές της λίστας:
* Show only course categories
* Show a list of courses without categories
* Show both categories with their courses

Εκτός από την πρώτη περίπτωση, ένας σύνδεσμος more... θα εμφανίζεται στο τέλος της λίστας. Γι 'αυτό το σύνδεσμο καθορίζουν:

* Το μέγιστο αριθμό μαθημάτων που θα προβάλλονται ανά κατηγορία
* Τη διεύθυνση που παραπέμπει το url "More...". Επιλέξτε ένα από:
* Τις σελίδες του WP που προβάλλουν τη λίστα με τα μαθήματα από το moodle μέσω του shortcode του plugin.
* Το moodle site που έχει δηλωθεί από τις ρυθμίσεις του plugin
* Και other...

Εάν επιλέξετε other... ορίστε το άλλο URL όπως έχετε ορίσει το categoryid
Προσθέστε το MooCView shortcode στη σελίδα ενός άρθρου

Το shortcode του plugin είναι: [moodle_detailed_courses]

Μπορείτε στο shortcode να βάλετε επιπλέον την παράμετρο viewtype, και να ορίσετε μία από τις παρακάτω τιμές:
* list: προβάλει σε λίστα τα μαθήματα με τον τίτλο, την περίληψη και τους καθηγητές
* table: προβάλλει τα μαθήματα σε ένα DataTable με δυνατότητες στοίχισης των σειρών του και αναζήτησης

Το shortcode ορίζεται με τους παρακάτω τρόπους:

* [moodle_detailed_courses]
* [moodle_detailed_courses viewtype='list']
* [moodle_detailed_courses viewtype='table']