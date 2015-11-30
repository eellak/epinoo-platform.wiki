Τοποθέτηση μιας ιστοσελίδας Epinoo WordPress στο web server. Κάτεβάστε ένα snaphost του wordpress και εγκαταστήστε το σε ένα κατάλληλο vhost ώστε να δημιουργηθεί το wp-config.php για την εγκατάσταση. Δείτε wordpress.pp για περισσότερες λεπτομέρειες ( https://github.com/eellak/epinoo-installation-scripts/blob/master/wordpress.pp ). Ο χρήστης μπορεί να χρειαστεί να εγκαταστήσει και άλλες επεκτάσεις – plugins στο wordpress.
Σημείωση: Η παράμετρος FACTER_MOODLE πρέπει να καθοριστεί, αφού o apache εξαρτάται από αυτό. Θα πρέπει να καθοριστεί στη συνέχεια.

Παράδειγμα:

`make wordpress FACTER_WORDPRESS=wp.example.com FACTER_MOODLE=moodle.example.com FACTER_DEFAULT_IP=1.2.3.4`

Δεν θα χρειαστεί να κάνετε λήψη της πλατφόρμας από το σχετικό αποθετήριο (https://wordpress.org/download/), καθώς η εγκατάσταση γίνεται αυτοματοποιημένα.

Αφού ολοκληρωθεί η αρχική εγκατάσταση, επισκεφτείτε το url του wordpress σας όπου παρέχει κάποιες τελικές λεπτομέρειες για την εγκατάσταση.

Επιπρόσθετα θα πρέπει να εγκατασταθούν και τα plugins:
* Cassava: A WordPress CAS Server: https://wordpress.org/plugins/wp-cas-server/
* BuddyPress: https://wordpress.org/plugins/buddypress/
* CE WP-Menu per Page: https://wordpress.org/plugins/ce-wp-menu-per-page/
* GEO my WP: https://wordpress.org/plugins/geo-my-wp/
* OSM: http://wp-osm-plugin.hanblog.net/
* rtMedia for WordPress, BuddyPress and bbPress: https://wordpress.org/plugins/buddypress-media/
* Shibboleth: https://wordpress.org/plugins/shibboleth/
* Super RSS Reader: https://wordpress.org/plugins/super-rss-reader/
* Widget Shortcode: https://wordpress.org/plugins/widget-shortcode/
