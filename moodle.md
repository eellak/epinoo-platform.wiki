Κατεβάστε το λογισμικό Moodle από το αποθετήριο Moodle (GIT: //git.moodle.org/moodle.git) και προσαρμόσετε το ανάλογα με τις ανάγκες σας. Ο κεντρικός φάκελος της εγκατάστασης του Moodle βρίσκεται στο FACTER_WWW_USER (δείτε παραπάνω). Μπορεί να χρειαστεί να εγκαταστήσετε μέσω του Moodle web interface και διάφορες άλλες επεκτάσεις της πλατφόρμας.
Η προεπιλεγμένη διεύθυνση URL είναι σε HTTPS. Αν θέλετε να το αλλάξετε το ορίζετε από την παράμετρο FACTER_MOODLE_URL.
Σημείωση: Η παράμετρος FACTER_WORDPRESS πρέπει να καθοριστεί, αφού ο apache εξαρτάται από αυτό. Θα πρέπει να οριστεί στη συνέχεια.

Παράδειγμα:

`Make moodle FACTER_WORDPRESS=wp.example.com FACTER_MOODLE=moodle.example.com FACTER_DEFAULT_IP=1.2.3.4`

Δεν θα χρειαστεί να κάνετε λήψη της πλατφόρμας από το σχετικό αποθετήριο (https://download.moodle.org/), καθώς η εγκατάσταση γίνεται αυτοματοποιημένα.

Επίσης θα πρέπει να γίνει εγκατάσταση των plugins: 
* BigBlueButtonBN: https://moodle.org/plugins/view/mod_bigbluebuttonbn
* moodle CAS server (SSO) with user-attribute release: https://github.com/middlebury/Moodle-auth_casattras

Μετά την εγκατάσταση του Big Blue Button θα πρέπει γίνουν οι παρακάτω ρυθμίσεις στο BigBlueButtonBN plugin. Στα server url θα πρέπει να ορίσετε το url του bbb σύμφωνα με τις οδηγίες, καθώς και το Shared secret (για περισσότερες πληροφορίες δείτε εδώ: http://docs.bigbluebutton.org/install/bbb-conf.html#secret ).

