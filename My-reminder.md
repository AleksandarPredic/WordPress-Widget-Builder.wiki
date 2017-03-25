## Maybe To do



## Maybe Bugs

#### Invalid taxonomy

Ovo se desava jer predic-widget/predic-widget.php na liniji add_action( 'after_setup_theme', array( $this, 'create_widgets' ), 20 );
registrue widget sa register_widget(). Ako to uradim na init sto je jedini sledeci hook, tada widget-i nisu registrovani jer je suvise kasno.

Kada se za select options kreira funkcija koja se po starom poziva da odmah po definisanju form_fields array-a kada se kreira widget odstampa options za select, tada je mnogo rano
tj pre init pa ne postoje sve taksonomije tj product_cat tj daje invalid taxonomy.

Jedno resenje je koje sam sada implementirao je da za select moze da se prosledi funkcija koju posle select pozove i koja opali kasnije tek kada se stampa admin forma tj polje. Tada se odstampaju options polja.

Drugo resenje je da prepisem nacin na koji radi sve i da se svi form fields tek tada generisu, tj tada da se kreira array form_fields iz neke funkcije