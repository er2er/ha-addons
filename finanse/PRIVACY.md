# Finanse: privacy and terms / prywatność i warunki

## English

**What it is.** Finanse is a private, self-hosted Home Assistant add-on used by one household to manage its own rental bookkeeping (invoices, taxes, bank transactions). It is not a public service: there are no customers, no sign-up and no users other than the account owners themselves. Use is personal and non-commercial.

**Bank data (Enable Banking).** The add-on reads account information, balances and transactions (read-only, AIS) only from accounts that belong to the person who linked them, with their explicit consent given in their bank. No payments are initiated.

**Where data goes.** Data is stored only in the owner's own Home Assistant instance (an encrypted SQLite database) and in the owner's encrypted backups. It is not sold, shared or sent to third parties, except to the services needed for the owner's own obligations (e.g. the Polish e-invoicing system KSeF and tax authorities). Private keys are stored encrypted.

**Retention and deletion.** Data is kept as long as required for tax records. Consent can be withdrawn at any time in the bank or by removing the connection in the add-on; the owner can delete the data.

**Terms.** The software is provided as is, for the owner's own use, without warranty. Nobody else is offered access to it.

**Contact.** Open an issue in this repository: https://github.com/er2er/ha-addons/issues

## Polski

**Czym jest.** Finanse to prywatny dodatek Home Assistant, uruchamiany na własnym serwerze jednego gospodarstwa domowego do prowadzenia jego rozliczeń najmu (faktury, podatki, transakcje bankowe). To nie jest usługa publiczna: nie ma klientów, rejestracji ani innych użytkowników niż sami właściciele kont. Użytek osobisty, niekomercyjny.

**Dane bankowe (Enable Banking).** Dodatek tylko odczytuje dane rachunków, salda i transakcje (AIS), wyłącznie z rachunków należących do osoby, która je podpięła, za jej zgodą udzieloną w banku. Nie zleca płatności.

**Gdzie trafiają dane.** Wyłącznie do własnej instancji Home Assistant właściciela (zaszyfrowana baza SQLite) i do jego zaszyfrowanych kopii. Dane nie są sprzedawane ani udostępniane innym, poza usługami potrzebnymi do obowiązków samego właściciela (np. KSeF, urząd skarbowy). Klucze prywatne są przechowywane w postaci zaszyfrowanej.

**Przechowywanie i usunięcie.** Dane są trzymane tak długo, jak wymagają tego przepisy podatkowe. Zgodę można w każdej chwili wycofać w banku albo usuwając połączenie w dodatku; właściciel może usunąć dane.

**Warunki.** Oprogramowanie jest udostępnione „tak jak jest”, do własnego użytku właściciela, bez gwarancji. Nikomu innemu nie oferujemy do niego dostępu.

**Kontakt.** Zgłoszenie w tym repozytorium: https://github.com/er2er/ha-addons/issues
