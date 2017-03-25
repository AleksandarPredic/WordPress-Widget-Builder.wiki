## Maybe To do
* Pogledati ovaj primer i videti deo za cache. Mozda moze da se napravi da factory na svaki save pravi cache rezultata da ne vadi iz baze. https://github.com/WebDevStudios/CMB2-Snippet-Library/blob/master/widgets/widget-example.php
* Mozda nesto za cache kao ovde https://github.com/tommcfarlin/WordPress-Widget-Boilerplate
* Pogledaj ove fajlove za recimo cache widget ili neke definicije
    * /var/www/html/Wordpress_functions/widgets/boilerplates/cmb2.php
    * /var/www/html/pb_theme/wp-includes/widgets/class-wp-widget-text.php
* Napraviti podrsku za 'customize_selective_refresh' => TRUE
* Napraviti da moze da se doda custom sanatizacija za polje kada se popunjava form_fields
* Napraviti ako je moguce da svaka klasa za field ima i kakva je sanatizacija za update funkciju u factory klasi
* Dodaj readme.txt kao sto zahteva wp.org unutar plugin-a


## Maybe Bugs

#### Invalid taxonomy

Ovo se desava jer predic-widget/predic-widget.php na liniji add_action( 'after_setup_theme', array( $this, 'create_widgets' ), 20 );
registrue widget sa register_widget(). Ako to uradim na init sto je jedini sledeci hook, tada widget-i nisu registrovani jer je suvise kasno.

Kada se za select options kreira funkcija koja se po starom poziva da odmah po definisanju form_fields array-a kada se kreira widget odstampa options za select, tada je mnogo rano
tj pre init pa ne postoje sve taksonomije tj product_cat tj daje invalid taxonomy.

Jedno resenje je koje sam sada implementirao je da za select moze da se prosledi funkcija koju posle select pozove i koja opali kasnije tek kada se stampa admin forma tj polje. Tada se odstampaju options polja.

Drugo resenje je da prepisem nacin na koji radi sve i da se svi form fields tek tada generisu, tj tada da se kreira array form_fields iz neke funkcije


#### Customizer ne radi color field

Ne radi refreash conteent kada se menja boja u customizer-u: Ovo moze da resi selectiveRefreash za widget