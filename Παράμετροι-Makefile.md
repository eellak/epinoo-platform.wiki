Μεταβλητή  και  Περιγραφή
* **FACTER_WORDPRESS**: Το όνομα του web site (vhost του apache) του επινοώ website, το προκαθορισμένο είναι το epinoodev.ellak.gr
* **FACTER_MOODLE**: Το όνομα του web site (vhost του apache) του επινοώ website, το προκαθορισμένο είναι το moodledev.ellak.gr
* **FACTER_MOODLE_DB_PWD**: Ο κωδικός πρόσβασης για το λογαριαμό της MySQL βάσης δεδομένων του Moodle. Ο χρήστης μπορεί να είναι διαφορετικός από τον προκαθορισμένο.
* **FACTER_DEFAULT_IP**: Η διεύθυνση IP address που ακούει ο apache web server.
* **FACTER_WORDPRESS_IP:Η **διεύθυνση IP που ακούει το Wordpress Epinoo vhost. Μπορείτε να ορίσετε το Wordpress και το Moodle να ακούν σε διαφορετικές διευθύνσεις.
* **FACTER_MOODLE_IP**: Η διεύθυνση IP  που το Moodle vhost ακούει. Προκαθορισμένη έχει οριστεί η FACTER_DEFAULT_IP.
* **FACTER_MOODLE_SSL_DIR**: Ο φάκελος που περιλαμβάνει το SSL certificate για το Moodle web site. Ο προκαθορισμένος είναι ο /etc/ssl/yourname
* **FACTER_MOODLE_SSL_CERT**: Το SSL certificate που χρησιμοποιείται από το Moodle vhost. Προκαθορισμένη είναι η διαδρομή FACTER_MOODLE_SSL_DIR/ssl.crt.
* **FACTER_MOODLE_SSL_KEY**: Το private key που χρησιμοποιείται από το Moodle vhost. Προκαθορισμένο είναι το FACTER_MOODLE_SSL_DIR/ssl.key. Το αρχείο δεν πρέπει να είναι σε δημόσιο φάκελο.
* **FACTER_MOODLE_FULLNAME**: Μία περιγραφή του Moodle web site.
* **FACTER_MOODLE_SHORTNAME**: Μία σύντομη περιγραφή του Moodle web site.
* **FACTER_MOODLE_ADMINPASS**: Το password του διαχειριστή του Moodle website. Θα πρέπει να οριστεί κάτι διαφορετικό από την προεπιλογή.
* **FACTER_MOODLE_URL**: Το url του Moodle website.  Προκαθορισμένο είναι το http://FACTER_MOODLE.
* **FACTER_LISTEN_PORT**: Ο αριθμός της πόρτας που ο web server ακούει από τις συνδέσεις HTTP. Προκαθορισμένη είναι η πόρτα 80.
* **FACTER_LISTEN_SSL_PORT**: Ο αριθμός της πόρτας που ο web server ακούει από τις συνδέσεις HTTP. Προκαθορισμένη είναι η πόρτα 443.
* **FACTER_WWW_ROOT**: Ο root φάκελος του web server. Ο προκαθορισμένος είναι ο /var/www
* **FACTER_WORDPRESS_ROOT**: Ο κεντρικός φάκελος του wordpress Epinoo vhost. Προκαθορισμένος είναι ο FACTER_WWW_ROOT/FACTER_WORDPRESS
* **FACTER_MOODLE_ROOT**: Ο κεντρικός φάκελος του Moodle vhost. Προκαθορισμένος είναι ο FACTER_WWW_ROOT/FACTER_MOODLE
* **FACTER_WWW_USER**: Προκαθορισμένος είναι ο www-data (για Ubuntu), Ο χρήστης που έχει δικαιώματα read και write στα www directories, δείτε moodle εγκατάσταση παρακάτω.
* **FACTER_WORDPRESS_DB_PWD**: Ο κωδικός πρόσβασης για τη MySQL βάση δεδομένων του wordpress Epinoo. Θα πρέπει να ορίσετε διαφορετικό κωδικό από τον προκαθορισμένο.
* **FACTER_WORDPRESS_UNIQUE_PHRASE**: Ένας μοναδικός κωδικός πρόσβασης για τη διαχείριση του Epinoo website. Θα πρέπει να ορίσετε διαφορετικό κωδικό από τον προκαθορισμένο.
* **FACTER_FFMPEG_VERSION**: Η τρέχουσα ffmpeg έκδοση για το BBB.
