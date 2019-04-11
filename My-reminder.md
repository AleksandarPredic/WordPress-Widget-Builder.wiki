## To do

### 1. Image field

Prihvata i vraća različite vrednosti (broj, tekst, url) što prebacuje odgovornost na korisnika plugina da predvidi sve moguće opcije i tretira vraćenu vrednost. Vidim da je za preview predviđeno da bude ili postojeći attachment id ili url ili prazno. Međutim, i tu je moguće upisati bilo koji broj, text ili url. Dakle, tu ima prostora da se pojača provera vrednosti i za preview pa, samim tim, i da se odmah pripremi vrednost za krajnjeg korisnika. (feature wish: možda i da se doda neki radio da biraš koju vrednost želiš da ti vrati: attachment obj, url, id..)

Možda nije loše pogledati kako je to rešeno u customizeru:
* class - https://developer.wordpress.org/reference/classes/wp_customize_image_control/
* sanitize - https://github.com/WPTRT/code-examples/blob/master/customizer/sanitization-callbacks.php#L140,L176

### 2. Deactivate i delete

Na deaktivaciji plugina se widgeti ne vide u inactive ali ostaju u bazi tako da, ako se ponovo aktivira plugin, sve je tu. Međutim,
kada se plugin obriše i dalje ostaju unosi u bazi, na dva mesta u wp_options: 

* sidebars_widgets sadrži id-eve svake instance 
* $config['base_id'] pravi svoju opciju i sadrži vrednosti za svaki field svake instance

Ovo bi bilo super da se obriše iz baze pri brisanju plugina. Nisam sigurna da li je ovo required na wp.org ali se smatra dobrom praksom. Ima dokumentacije u Plugin Handbooku https://developer.wordpress.org/plugins/the-basics/uninstall-methods/

### 3. Using the_widget() funkciju

Trenutno klasa Predic_Widget_Factory extends WP_Widget registruje svaki widget kao istu klasu. Tako da nije moguce napraviti instancu widget-a izvan admin dela wp-a. Videti da li moze da se ova funkcija koristi https://codex.wordpress.org/Function_Reference/the_widget i modifikovati sve da bi moglo

### 4. Dokumentacija

Ja volim puno dokumentacije i komentara, i dopada mi se što ima svega toga koliko hoćeš. Međutim, mislim da bi mogao pojačati primere za renderovanje outputa. Kako bi, recimo, izgledala kompletna example_widget() funkcija sa html outputom za postojeće example fieldove. Mislim, nije nemoguće zaključiti gde šta ide ali je mnogo lakše imati sve spremno za copy/paste pa odatle editovati prema potrebi.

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

### 5. Languages - Make plugin translation ready

Create .pot file

## Maybe Bugs

#### Invalid taxonomy

Ovo se desava jer predic-widget/predic-widget.php na liniji add_action( 'after_setup_theme', array( $this, 'create_widgets' ), 20 );
registrue widget sa register_widget(). Ako to uradim na init sto je jedini sledeci hook, tada widget-i nisu registrovani jer je suvise kasno.

Kada se za select options kreira funkcija koja se po starom poziva da odmah po definisanju form_fields array-a kada se kreira widget odstampa options za select, tada je mnogo rano
tj pre init pa ne postoje sve taksonomije tj product_cat tj daje invalid taxonomy.

Jedno resenje je koje sam sada implementirao je da za select moze da se prosledi funkcija koju posle select pozove i koja opali kasnije tek kada se stampa admin forma tj polje. Tada se odstampaju options polja.

Drugo resenje je da prepisem nacin na koji radi sve i da se svi form fields tek tada generisu, tj tada da se kreira array form_fields iz neke funkcije

#### Ispraviti textdomain 
Trenutno imamo vise textdomain-a u upotrebi, ostaviti samo predic_widget.
- predic_widget
- textdomain
- pbtheme

u klasi \src\themes\framed\library\inc\widgets_framework\vendor\predic-widget\class\class-predic-widget-factory.php na liniji 328 , nedostaje textdomain. 

#### Customizer ne radi color field

Ne radi refreash conteent kada se menja boja u customizer-u: Ovo moze da resi selectiveRefreash za widget