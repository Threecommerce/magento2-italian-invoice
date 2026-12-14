# Changelog

Tutte le modifiche rilevanti a questo modulo sono documentate in questo file.

Il formato è basato su [Keep a Changelog](https://keepachangelog.com/it/1.1.0/)
e questo progetto aderisce al [Semantic Versioning](https://semver.org/lang/it/).

## [1.2.1] - 2026-12-14
### Aggiunto
- Test unitari del modulo (`Test/Unit`, 61 test) e workflow GitHub Actions "Test" su PHP 8.1 e 8.4. Coprono la validazione dei dati fattura (Codice Fiscale con omocodia, Partita IVA, SDI, PEC, clienti esteri, azienda o privato) e la normalizzazione sull'indirizzo, i controlli nel checkout da cliente loggato e ospite e prima della creazione dell'ordine, la copia dei dati sull'ordine e sulla spedizione (Loki Checkout), il layout del checkout Luma, la visibilità della Partita IVA, i campi nel form indirizzo e la schema patch. La build su repo.threecommerce.it parte solo se i test passano.

### Modificato
- Le dipendenze Magento per i test (dal mirror Mage-OS) sono solo in `require-dev`; `Test`, `phpunit.xml.dist` e `.github` sono esclusi dal pacchetto. Nessun cambiamento al codice del modulo.

## [1.2.0] - 2026-12-04
### Aggiunto
- Supporto a **Loki Checkout** (Hyvä e Luma), senza moduli aggiuntivi: sezione "Dati per la fattura" nello step di pagamento con "Richiesta fattura", "Sono un'azienda o un libero professionista", Codice Fiscale, PEC e Codice destinatario SDI (PEC e SDI solo per aziende/professionisti). I campi sono componenti Loki (`etc/loki_components.xml`) salvati sull'indirizzo di fatturazione del quote e copiati anche sulla spedizione (`Observer/Loki/SyncInvoiceFieldsToShipping`), così restano anche con "fatturazione = spedizione". La validazione è quella lato server già esistente: con dati non validi l'ordine viene rifiutato con il messaggio del modulo. Solo layout, template, JS e un observer su un evento di Loki: nessuna classe PHP dipende da Loki.

## [1.1.4] - 2026-12-02
### Modificato
- Hyvä checkout: `js/hyva/invoice-fields.js` è caricato con `defer`, così non blocca più il rendering della pagina. Il componente si registra comunque su `alpine:init`, prima che parta Alpine.

## [1.1.3] - 2026-11-30
### Corretto
- Hyvä checkout: il componente Alpine `tcInvoiceFields` dei campi "Richiedi fattura" era registrato con uno `<script>` inline nel template, bloccato da una Content-Security-Policy senza `unsafe-inline` (i campi non si aprivano). Ora è in `js/hyva/invoice-fields.js`, caricato nel `<head>` dal layout `hyva_onestepcheckout_index_index.xml`. Nessun cambio di comportamento.

## [1.1.2] - 2026-11-30
### Corretto
- Hyvä: la rubrica (Aggiungi/Modifica indirizzo) andava in errore con "Call to a member function getRegionJson() on null". Il layout `customer_address_form.xml` sostituiva il template del tema con quello Luma del modulo, che su Hyvä non ha l'argomento `region_provider` e usa RequireJS. Il nuovo `hyva_customer_address_form.xml` rimette il template del tema e toglie lo script di validazione Luma.
- Hyvä: la registrazione usava il template Luma del modulo (`form/register.phtml`): errore JS "require is not defined", nessuna validazione del form, stile Luma; con i campi indirizzo attivi andava in errore come la rubrica. Il nuovo `hyva_customer_account_create.xml` rimette il template del tema.
- Su Hyvä i campi fattura restano quindi nel checkout (One Step Checkout Magewire), non in registrazione e rubrica. Luma e Breeze non cambiano.

## [1.1.1] - 2026-10-30
### Modificato
- Template Hyvä dei campi fattura: nessuna espressione Alpine inline (`{ req: false, biz: '0' }`, `biz === '1'`, `$event.target…`), ma il componente `tcInvoiceFields` registrato con `Alpine.data`. Funziona con la build CSP di Alpine (tema `Hyva/default-csp`). Nessun cambio di comportamento.

## [1.1.0] - 2026-10-14

### Added
- Validazione lato server dei dati fattura quando il cliente richiede la fattura (`Model/Validator/InvoiceDataValidator.php`, puro, + `Model/InvoiceDataValidation.php`):
  - privato: Codice Fiscale persona fisica obbligatorio (16 caratteri, omocodia e carattere di controllo);
  - azienda/professionista: Partita IVA obbligatoria (11 cifre con cifra di controllo, prefisso `IT` e spazi rimossi), CF facoltativo (16 caratteri o numerico 11);
  - PEC (se indicata) email valida; Codice destinatario SDI (se indicato) 7 caratteri alfanumerici (6 per la PA);
  - regole italiane (CF/P.IVA/SDI) applicate solo con paese di fatturazione IT; valori normalizzati (CF/SDI maiuscoli).
- Punti di controllo: before plugin su `PaymentInformationManagement` e `GuestPaymentInformationManagement::savePaymentInformationAndPlaceOrder` (errore REST leggibile, checkout Breeze/Luma) e before plugin su `QuoteManagement::submit` come rete di sicurezza per tutti i canali (GraphQL Hyvä/Magewire, admin).
- Messaggi d'errore traducibili (`i18n/it_IT.csv`). README.

### Fixed
- Il flag "Enable Module" ora è rispettato ovunque: plugin pagamento/billing, observer quote→ordine, `LayoutProcessor` del checkout Luma, plugin visibilità P.IVA (torna al comportamento core), override dei template registrazione/indirizzo (`ifconfig` sul `setTemplate`: da disabilitato si usano i template core, che mostrano di nuovo azienda e P.IVA), JS di validazione inerte se i campi fattura non sono presenti.
- `PaymentInformationInterceptor`: rimosso il log di debug che scriveva i dati fattura (CF) nel log `asf`.
- `CopyQuoteToOrder`: rimosso il `save()` anticipato dell'indirizzo ordine (poteva lasciare righe orfane in `sales_order_address` se il place falliva); usa il quote dell'evento.
- `LayoutProcessor`: `afterProcess()` restituiva `null` con valori di `display_billing_address_on` diversi da 0/1; protetto l'accesso a `payments-list` mancante.
- Template indirizzo My Account: `company` e `vat_id` stampati senza escape (XSS); etichette escapate; campo P.IVA `type="text"` (con `number` si perdevano gli zeri iniziali), PEC `type="email"`.
- Template admin "Invoice Information": etichette escapate.
- Mixin JS checkout: copiavano tutti i custom attribute dell'indirizzo in `extension_attributes` (attributi di altri moduli non dichiarati facevano fallire la REST con errore di input); ora solo i campi fattura.
- JS di validazione: controllo cifra di controllo P.IVA, SDI a 6/7 caratteri, traduzione "Sdi code not valid.".
- `Helper/Data`: rimosse proprietà tipizzate inutilizzate con classi non importate; `isEnabled()` accetta lo store id.

### Changed
- `composer.json`: rimossa la `version` hardcoded (la versione la dà il tag).

## [1.0.5] - 2026-07-08

### Fixed
- ACL: il file era in `etc/adminhtml/acl.xml` (percorso non letto da Magento, che carica gli ACL solo da `etc/acl.xml`) e usava come root `<acl>` invece di `<config><acl>`. Di conseguenza la risorsa `Threecommerce_ItalianInvoice::configuration` referenziata da `system.xml` non veniva registrata nell'albero ACL. Spostato in `etc/acl.xml` con la struttura `<config>` corretta.

## [1.0.4] - 2026-07-08

### Fixed
- Compatibilità PHP 8.4: parametro `$billingAddress` di `beforeSavePaymentInformationAndPlaceOrder()` in `Model/PaymentInformationInterceptor.php` reso nullable esplicito (`?AddressInterface`). Assorbe la patch composer PHP 8.4 che il progetto store applicava su questo modulo.

## [1.0.3]

## [1.0.2]

## [1.0.1]

## [1.0.0]
