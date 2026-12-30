# vestadomus.it — istruzioni per Claude Code

Sito di Vesta Srls Unipersonale, società di gestione affitti brevi e medi. Le pagine località parlano al PROPRIETARIO di casa, non all'ospite: il profilo degli ospiti serve solo a dimostrare conoscenza del mercato.

Sul sito lavorano due persone (Flavio e Federico). Rispondi sempre in italiano.

## Come si lavora

- All'inizio di ogni sessione esegui `git pull` per partire dall'ultima versione.
- Prima di applicare una modifica mostrala e aspetta conferma.
- "Pubblica" significa: commit con messaggio chiaro in italiano + `git push` su `main`. Netlify pubblica in automatico in circa un minuto. Mai pubblicare senza richiesta esplicita.
- Non trascinare mai cartelle su Netlify: il repo è l'unica fonte del sito.
- Il repo è PUBBLICO: non aggiungere note interne, dati di proprietari, contratti, prezzi riservati o credenziali.
- Prima di ogni commit che tocca le pagine lancia `python3 tools/verifica.py` (controlla canonical, hreflang, sitemap, meta, H1, JSON-LD e FAQ, div per sezione, griglie nelle sezioni con foto, foto ripetute, form, link interni, "Vesta Domus", "deduzione" e la duplicazione tra pagine IT). Se trova errori, non si pubblica.
- Dopo ogni pubblicazione ricorda all'utente: reinviare sitemap.xml su Google Search Console e Bing Webmaster Tools, richiedere l'indicizzazione delle pagine nuove o modificate (max 10-12 URL al giorno, sempre con slash finale), controllare online che le copertine si vedano.

## Struttura

- HTML statico puro, nessun build system. Una cartella per pagina con `index.html`, cartelle `it/` ed `en/`.
- Pagina Servizi: /it/servizi/ e /en/services/ (slug EN diverso), linkata dal footer di tutte le pagine ("I servizi" / "Services") e dalle pagine località. Si rigenera con `docs/seo/servizi/build-servizi-it.py` e `build-servizi-en.py`.
- Nella radice: `sitemap.xml`, `robots.txt`, `llms.txt`, `_redirects` (deve restare in radice: contiene il 301 di /referral-materiali verso /it/), cartella `og/`, script `self-host-immagini.py`.
- La root vestadomus.it è solo un redirect verso /it/: non arricchirla.
- 21 coppie IT/EN. Slug IT: team, milano, lago-di-como, bellagio, lombardia, cervinia, valtournenche, courmayeur, valle-d-aosta, cortina, liguria, sardegna, stintino, porto-san-paolo, teulada, sicilia, marzamemi, palermo, privacy, cookie-policy, più la home /it/.
- Slug EN diversi: lake-como, lombardy, aosta-valley, sardinia, sicily. Gli altri sono uguali (anche /en/milano/).
- Hub regionali: Lombardia (Milano, Lago di Como, con Bellagio sotto Lago di Como), Valle d'Aosta (Cervinia, Valtournenche, Courmayeur), Sardegna (Stintino, Porto San Paolo, Teulada), Sicilia (Marzamemi, Palermo), Liguria (hub senza pagine figlie, slug /it/liguria/ e /en/liguria/). Cortina non ha hub.
- Tutti gli URL interni, canonical, og:url, hreflang, sitemap e llms.txt usano lo SLASH FINALE (es. /it/milano/).
- Tre hreflang per pagina (it-IT, en, x-default), reciproci; il selettore `<a class="lang">` punta all'hreflang dell'altra lingua.
- Ogni pagina ha `<meta property="og:site_name" content="Vesta">` subito dopo `og:type`: senza, Google mostra "Vesta Domus" come nome del sito. Nel footer la partita IVA si scrive "P.IVA" (EN "VAT no.").
- Accessibilità e agenti AI (dal 28/12/2026): ogni pagina ha il contenuto tra `<main>` (dopo la nav) e `</main>` (prima del footer); nei moduli ogni `<label>` ha `for` uguale all'`id` del campo (`f-<name>`); `robots.txt` nomina i bot AI consentiti.
- Tabella adempimenti (`.gtable`) delle pagine località: sotto i 640 px diventa a schede con l'etichetta "Chi lo gestisce:" / "Who handles it:" (CSS nella pagina). Nelle pagine nuove copiare anche questa regola.
- Ogni modifica trasversale a più pagine va fatta con uno script, poi verificata su tutte le pagine coinvolte.
- `tools/` (script di verifica) sta nel repo ma è bloccata online da `_redirects`.
- `docs/` contiene la documentazione interna (dati località verificati, note di progetto, brief, lista Da fare in `docs/da-fare.md`): è in `.gitignore`, resta SOLO in locale e non va mai committata né pubblicata. Si condivide a parte. Se manca, chiedila all'utente. Dove i brief contraddicono questo file, vale questo file.
- Quando si prende una decisione nuova o si chiude un punto, aggiorna questo file (se la regola non è riservata) e `docs/da-fare.md`.

## Pagina località

Ordine sezioni: nav con selettore lingua e dropdown per regione → hero (breadcrumb visibile, kicker, H1, riga "Aggiornato a <mese anno>", lead) → mercato (id="mercato", con frase e link all'hub) → punti di forza → servizi → sezioni locali (zone id="zone", prezzi e stagionalità, adempimenti) → FAQ (id="faq") → form (id="valutazione") → box "Altre località" (Mare/Montagna/Città/Laghi) → footer con colonne Regioni e Località.
Eccezione Milano (modello "pagina proprietari", dal 13/11/2026, in attesa dell'ok di Flavio prima della pubblicazione): hero con riga 80 immobili / 6.100 ospiti, tre punti brevi e pulsanti valutazione + WhatsApp → cosa facciamo (sei voci e frase con link alla pagina Servizi) → costi con le barre a confronto (Con Vesta / Calcolo sul lordo, prenotazione di esempio da 600 €) e pulsante verso il form → portale proprietario con l'immagine del calendario (dati di esempio) → valorizzazione con la scheda Statuto 8 → come si comincia → FAQ compatte (su due colonne su desktop) con dentro mercato, zone, adempimenti, fisco e le altre sezioni, testi e fonti invariati → form. Lo stile sta in /css/proprietari.css. Le FAQ dello schema seguono l'ordine visibile. Non estendere ad altre località senza richiesta.

- Stile: sfondo #FAFAFA, teal #2A7971, teal scuro #184440, grigio-verde #5f7d78; Cormorant Garamond per i titoli, Inter per il testo; icone Lucide caricate a fine body.
- Sezioni con foto: struttura `wrap split` (immagine in `.ph`, testo a fianco), alternate con `.rev`. Sezioni solo testo: `sec-head` + `prose`. Mai griglie di card dentro una sezione con foto.
- Breadcrumb: `div class="bcn" role="navigation"`, MAI il tag `nav` (il sito rende sticky ogni nav).
- Menu mobile: ordine flex brand, burger, nlinks, nav-r; non alterarlo.
- Dropdown "Destinazioni" (home e team IT/EN): ogni regione è un `<span class="ndgrp">` con titolo `.ndg` e i suoi link; su desktop (≥861 px) il menu va su due colonne (CSS `columns:2`), così non supera l'altezza dei portatili. Una nuova località va dentro il gruppo della sua regione, una nuova regione in un nuovo `ndgrp`. Quando le località saranno molte di più si valuterà un pannello a cascata (regioni a sinistra, città a destra).
- Un solo blocco JSON-LD con `@graph`. Le FAQ dello schema coincidono parola per parola con quelle visibili; name/description del nodo WebPage coincidono con title e meta description. Convenzione @id: `<base>/#organization`, `<base>/#website`, `<url>#webpage`, `#breadcrumb`, `#place`, `#service`, `#faq`.
- Nuova pagina = copia di una esistente. Subito dopo correggi: canonical, og:url, hreflang, selettore lingua, oggetto del form e campo nascosto pagina/page. Aggiungila a sitemap.xml, llms.txt, dropdown, footer e box "Altre località" di tutte le pagine della lingua.

## Modello pagina proprietari (tools/modello-proprietari.py)

- Serve a portare una pagina località alla struttura di Milano senza rifarla a mano. Si usa solo su richiesta e dopo l'ok di Flavio sulla pagina di Milano.
- Per ogni pagina e lingua si scrive un file di testi in `docs/modelli/<slug>-<lingua>.json` (esempi: `docs/modelli/milano-it.json` e `milano-en.json`). I testi vanno scritti per la località, mai copiati da un'altra pagina.
- Prova: `python3 tools/modello-proprietari.py it/<slug>/index.html docs/modelli/<slug>-it.json --prova` scrive `_anteprima/MODELLO-<slug>-it.html` senza toccare la pagina. Senza `--prova` sovrascrive la pagina e aggiorna il lastmod in sitemap. Poi sempre `python3 tools/verifica.py` e controllo visivo, anche su mobile.
- Nel file di testi: `sostituite` (titoli delle sezioni vecchie rimpiazzate dalle nuove), `come.titolo` (sezione "Come si comincia"), `faq.ordine`, `faq.titoli` (titoli da trasformare in domande), `faq.unisci` (sezioni da unire, togliendo i punti doppi). Lo script avvisa se un titolo FAQ non è una domanda.
- `casa` (scheda di un immobile gestito) solo dove Vesta ha immobili: mai sulle pagine di servizio (Cortina, Courmayeur, Valtournenche, Palermo, Liguria). Gli hub restano esclusi.
- Lo script richiede beautifulsoup4 (`pip install beautifulsoup4`).
- Dal 20/11/2026 (feedback di Flavio del 17/11) il file di testi accetta anche: `canali` (fascia dei portali che scorre), `termine` (sezione breve/medio termine presa dalla FAQ indicata in `da`, con due schede), `perche` (sezione "Perché affidare" presa dalla FAQ, con `togli`, `aggiungi` e `citazioni` di recensioni vere, testo identico all'originale), `costi.domanda`/`costi.risposta` (domanda in H3 che entra nello schema FAQ), `portale.slide` (slider di schermate, `js/portal-slider.js`), `faq.aggiungi` (domande nuove) e `ordine_sezioni`. Gli sfondi delle sezioni si alternano da soli. Le immagini del portale ricostruite si rigenerano con `python3 tools/portale-svg.py it|en`.
- Canali: su Kross risultano Airbnb, Booking, Marriott, Vrbo (pochi immobili) e Google; Expedia no (verificato il 20/11/2026): non citarlo finché non è attivo.

## Regole editoriali

- Title sotto 60 caratteri, formato "Gestione Affitti Brevi a <Località> | Vesta". Description 120-160 caratteri, commerciale, chiusa dalla valutazione gratuita; senza CIN/CIR/IUN, senza "property manager", senza riferimenti turistici.
- Mai scrivere "Vesta Domus": il nome è "Vesta". Restano invariati dominio, email e ragione sociale.
- Termini nelle pagine IT: "gestione affitti brevi" è il termine principale (title, kicker, schema, titoli, frasi sui servizi); "property manager" resta come termine secondario, circa una volta per pagina (di solito in "Chi siamo"); "gestione Airbnb" va citata una volta nell'introduzione dei servizi ("nota anche come / spesso chiamata gestione Airbnb"), mai in evidenza in testa alla pagina. Vesta si presenta come "società di gestione affitti brevi" ("e medio termine" su home, Milano e hub Lombardia). Il team (9 persone) lavora da remoto e segue tutti gli immobili; nelle zone in cui ci sono immobili lo affiancano collaboratori locali (local host, housekeeping, manutenzione). Il team ha una pagina dedicata (/it/team/, /en/team/), linkata da menu e footer di tutte le pagine, dal pulsante "Conosci il team" (EN "Meet the team") nella sezione "Chi siamo" delle pagine località e hub, e con un link testuale nelle FAQ sul team; non dalla home. Mai "a distanza" nei titoli o in evidenza. Non citare nei testi la sede legale a Milano né Milano come città da cui si coordina tutto: l'indirizzo resta solo nei dati legali (footer, schema, privacy, cookie). In EN resta "property management".
- I sei blocchi (gestione completa, fiscalità, valorizzazione, per chi è il servizio, chi siamo, processo) stanno su tutte le pagine città, MAI sugli hub. Ogni pagina li ha formulati in modo diverso, con la località nel titolo. Dal 03/11/2026 l'elenco dei 16 servizi non sta più sulle pagine località: è nella pagina Servizi (/it/servizi/, /en/services/), con cosa è incluso, cosa è su richiesta e cosa resta al proprietario (fonte: modello di contratto di gestione, senza cifre). Sulle pagine località, alla fine dell'introduzione dei servizi, resta una frase con il link alla pagina Servizi. Restano identici di proposito solo i 4 passaggi del processo. Non copiare testi da una pagina all'altra.
- Eccezione: un hub senza pagine figlie (oggi solo la Liguria) è l'unica pagina che presidia la regione e porta i sei blocchi, variati come sulle pagine città; niente card "Affitti brevi a <Località>". Quando nasce la prima pagina città della regione, i sei blocchi si spostano sulla città e l'hub torna al modello standard. In Liguria non si elencano comuni o borghi come zone servite (solo le due riviere e le quattro province), per lasciarli alle future pagine città.
- Messaggio fiscale: Vesta fa da sostituto d'imposta, versa la cedolare secca calcolata sulla quota netta del proprietario (al netto di commissione e costi) e, dove previsto, inquadra parte delle spese come rimborso spese, così non rientrano nei ricavi e non vengono tassate. Vesta NON restituisce soldi al proprietario: mai "ti rimborsiamo", "ti riconosciamo il rimborso", "deduzione delle spese". Formulazione variata da pagina a pagina, sempre con "dove previsto" o equivalente. Il titolo della sezione fiscale non contiene la città e parla di vantaggi fiscali gestiti da Vesta, non di imposte o di netto. Sugli hub la sezione fiscale è solo un breve rimando alle pagine città.
- Milano non è una "curva piatta": mercato attivo tutto l'anno ma dinamico, con picchi di fiere ed eventi.
- Pagine di servizio (Vesta non ha immobili lì): Cortina, Courmayeur, Valtournenche, Palermo, Liguria. Niente "i nostri immobili" locali, niente numeri di unità o recensioni locali; i collaboratori locali si indicano come già presenti (non "attivati sul posto"). Leve consentite: "già operativi in Valle d'Aosta" (Cervinia) e "già operativi in Sicilia" (Marzamemi). In Liguria niente "già operativi in Liguria"; leva ammessa il dato ufficiale sui lombardi primo mercato italiano della regione. Ammessi anche qui i dati aziendali "Oltre 80 immobili gestiti in Italia" e "6.100 ospiti accolti da gennaio a ottobre 2026" (non sono dati locali; dal 23/10/2026 stanno insieme su tutte le pagine che mostrano gli 80 immobili). Non presentare la gestione come "a distanza" (né nei titoli né in evidenza).
- Cortina resta pagina di servizio: i collaboratori locali (local host, housekeeping, manutenzione) sono confermati, ma Vesta non dichiara immobili gestiti a Cortina. Niente frasi come "Dove abbiamo immobili, abbiamo persone in zona" (EN "Where we have properties, we have people on the ground").
- Valtournenche ha la struttura nuova dal 28/12/2026 (modello Courmayeur, senza case gestite): il messaggio è "si parte dal paese", con le due stagioni a confronto; mai presentarla come "Cervinia che costa meno". Date degli impianti da aggiornare ogni anno (cervinia.it).
- Valtournenche non riusa dati o testi della pagina Cervinia; Cervinia cita Valtournenche solo col link alla sua pagina. Copertura di Valtournenche: paese e zone limitrofe, non tutto il comune.
- Imposta di soggiorno: mai indicare importi.
- Pagine Sicilia: non parlare di modalità di check-in.
- Numeri e statistiche solo da fonti ufficiali verificate (vedi `docs/dati-localita.md`), con fonte, anno e perimetro territoriale (comune, comprensorio, provincia, regione). Niente BnbCalc per occupazione e tariffe. Mai lasciare segnaposto tipo "[DA VERIFICARE]" in pagina.
- Dopo ogni modifica di contenuto aggiorna la riga "Aggiornato a", il dateModified dello schema e il lastmod in sitemap.

## Pagine località divise (proprietari + guida)

- Dal 05/11/2026 Porto San Paolo è divisa in due pagine collegate da link normali (dal 28/12/2026 senza linguetta): la pagina proprietari (/it/porto-san-paolo/, /en/porto-san-paolo/), che deve convertire, e la guida (/it/guide/affitti-brevi-porto-san-paolo/, /en/guides/short-term-rentals-porto-san-paolo/) con mercato, zone, stagionalità, adempimenti e novità. È la pagina pilota: se clic e contatti migliorano, si divide allo stesso modo ogni pagina diventata troppo lunga.
- Pagina proprietari (dal 28/12/2026 con la struttura nuova, come Teulada): hero → cosa facciamo → quanto si fermano gli ospiti → casa gestita → portale proprietario → vantaggio fiscale → dove pubblichiamo → perché Vesta → come funziona → FAQ → form → altre località. Mercato, stagionalità e adempimenti restano nella guida.
- Guida: stessa foto della pagina proprietari, riquadro verso la gestione nell'hero, sezioni di mercato (id="mercato"), zone (id="zone"), stagionalità, per chi è il servizio, adempimenti e novità, due riquadri "Affidaci la casa" (dopo il mercato e dopo gli adempimenti) e barra fissa in basso; form con oggetto "(guida)" / "(guide)". Nel menu "Il mercato" e "Dove operiamo" della pagina proprietari puntano alla guida, "Servizi" e "FAQ" della guida alla pagina proprietari.
- Sulle pagine divise l'ordine delle sezioni e i sei blocchi si valutano sulla coppia di pagine, non sulla singola pagina.
- Niente linguetta tra le due pagine (tolta il 28/12/2026, le altre pagine non l'hanno): alla guida si arriva dal menu e dai link nel testo, dalla guida si torna alla pagina proprietari con i riquadri e con la barra in basso, che porta al form.

## Pagine ospiti (landing appartamenti)

Le pagine ospiti (prima: /it/cervinia/appartamenti/, /en/cervinia/apartments/) parlano a chi cerca casa in affitto, non al proprietario. Servono a separare i due pubblici nelle ricerche.

- Si scrivono anche in ottica di comunicazione e marketing, non solo SEO. Tono commerciale, niente formule tecniche.
- Title e H1 semplici ("Appartamenti in affitto a <Località>"): niente numero di appartamenti, niente "scegli la casa, controlla le date, prenota online".
- La sezione con le case si chiama "I nostri appartamenti a <Località>".
- Posizione, distanza dalle piste, garage o posti auto, ZTL e accesso, ski room, animali: vanno nella scheda del singolo appartamento, non in sezioni generali. "Come arrivare" resta solo generale (aeroporti, gomme invernali o catene).
- Sezione servizi: titolo "Prenota direttamente con noi" (non "prenoti da chi gestisce la casa", non "appartamenti gestiti da noi"). Elenca i servizi per l'ospite: prenotazione diretta senza intermediari né commissioni extra, assistenza, pulizie, lenzuola e asciugamani, kit di benvenuto, check-in, sconto skipass dove c'è. Solo servizi che Vesta ha davvero: si verificano sugli annunci di book.vestadomus.it.
- FAQ: niente domande banali scritte solo per il SEO ("Come prenotare…", "Quante persone…"). Per l'estate meglio una sezione "Vivere <Località> d'estate" che racconta cosa si fa.
- In fondo due blocchi per i proprietari: uno verso la pagina gestione della località ("Vesta può gestirla, anche se la usi tu per parte della stagione"), uno per chi ha casa in un'altra località verso la home.
- Quando l'anteprima è pronta, il link va inserito nel task su Monday: Flavio dà il feedback lì.
- Scheda in evidenza (`.apt.apt-feat`): una sola per pagina, sopra le schede; oggi Statuto 8 su Milano, scelta da Flavio.
- Filtro per zona su Milano (`js/zone-filter.js`): i chip `.zidx a` mostrano solo la zona scelta; "Tutte le zone" / "All areas" riporta tutto; senza JavaScript restano link alle sezioni.
- Slider foto (`js/apt-carousel.js`) su tutte le schede immobile, anche nelle pagine proprietari che mostrano immobili: 5 foto dal CDN Krossbooking, alt "<Nome> – foto N" / "– photo N".

## Adempimenti per regione

- Lombardia: CIR (uno per unità, da ROSS1000 dopo la comunicazione al SUAP, prima del CIN, da indicare negli annunci), CIN, ROSS1000 entro il 5 del mese, Questura entro 24 ore, imposta comunale.
- Valle d'Aosta: CIR dal Comune tramite piattaforma regionale, da esporre, poi CIN; ISTAT mensile; Questura entro 24 ore; imposta di soggiorno versata due volte l'anno.
- Veneto (Cortina): comunicazione di locazione turistica alla Regione su ROSS1000, che assegna il codice regionale; in Veneto il codice regionale non va esposto (nessun obbligo). CIN chiesto sulla BDSR partendo dal codice regionale, esposto con la targa all'ingresso esterno (in condominio anche sulla porta dell'appartamento) e indicato negli annunci. Alloggiati Web entro 24 ore, comunicazioni ISTAT su ROSS1000, imposta di soggiorno comunale (a Cortina la versa il gestore ogni trimestre, anche sulle prenotazioni Airbnb).
- Sardegna: IUN regionale e CIN, statistiche (SIRED/ROSS1000), Alloggiati Web, imposta comunale.
- Sicilia: CIR su Turist@t e CIN, entrambi da esporre; trasmissione giornaliera anche a movimento zero; Alloggiati Web.
- Liguria: comunicazione alla Regione e CITRA (da indicare in ogni annuncio e promozione; non confonderlo con il CITR delle strutture ricettive), CIN da esporre e negli annunci, flussi turistici su ROSS1000 (scadenze non verificate: non pubblicarle), Alloggiati Web entro 24 ore, imposta comunale dove prevista. Appartamenti ad uso turistico: massimo 30 giorni, oltre si passa al medio termine con contratto di locazione.

## Dati aziendali

- Vesta Srls Unipersonale, Via della Moscova 40-4, 20121 Milano, P.IVA 13127250960.
- Email info@vestadomus.it, PEC vesta.s.r.l@pec.it, WhatsApp https://wa.me/393517407898, Instagram https://www.instagram.com/vesta_domus
- Form Formspree: action https://formspree.io/f/mvzepzya; oggetto "Valutazione gratuita – <Località>" (EN "Free assessment – <Location>"; home "Contatto – Home – vestadomus.it") + campo nascosto "pagina" (EN "page") con l'URL.
- Prenotazioni: Krossbooking, book.vestadomus.it (dal 2026-10; prima vestadomus.kross.travel); foto degli appartamenti dal CDN cdn.krossbooking.com.
- GA4 G-91YC2FYM24, caricato SOLO dopo il consenso cookie (funzione vdApplyConsent). Eventi: generate_lead, whatsapp_click, booking_click, email_click.

## Foto

- Nessuna foto dipende da Base44: sono state tutte scaricate. Prima di toccare una foto controlla nel codice se il `src` punta a un file del sito o a images.unsplash.com.
- Foto nuove da Unsplash: `https://images.unsplash.com/<photo-id>?w=1600&q=80&auto=format&fit=crop`, preferendo foto geolocalizzate nella località. Con `python3 self-host-immagini.py` si possono poi ospitare sul sito in WebP 1600px qualità 80.
- Mai la stessa foto due volte nella stessa pagina; prima di sostituirne una, controlla in quali pagine compare.
- Un ID non valido fa sparire l'immagine senza errori (`onerror="this.remove()"`): verifica online prima di dichiarare rotta una foto, mai sostituirla per deduzione.
- Gli alt descrivono solo ciò che si vede; se non si sa dove è scattata, non nominare la località.
- Niente vedute grigie o tristi di Milano.

## Checklist prima di pubblicare

canonical = og:url = URL reale con slash · tre hreflang reciproci · selettore lingua coerente con l'hreflang dell'altra lingua · nessun link interno rotto · pagina in sitemap con lastmod aggiornato · dateModified e "Aggiornato a" aggiornati · title < 60 e description 120-160 · un solo H1 · JSON-LD valido con FAQ allineate · div bilanciate sezione per sezione (non solo sul totale) · nessuna foto ripetuta nella pagina · oggetto del form con la località giusta · og:site_name = Vesta · nessun "Vesta Domus".

L'unico `href="#"` ammesso è il pulsante "Impostazioni cookie" nel footer.
