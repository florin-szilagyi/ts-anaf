# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.7] - 2026-12-11

### Fixed

- UBL `supplierVatCode`: a seller whose `cac:PartyTaxScheme` has no tax scheme ID (common for suppliers that are not VAT payers) now returns that scheme's `CompanyID`. Before, the parser skipped it and returned the trade-register number from `PartyLegalEntity/CompanyID`.

## [2.0.6] - 2026-11-13

### Added

- `InvoiceInput.taxRepresentative`: the seller tax representative (BG-11, BG-12), written as `cac:TaxRepresentativeParty` with a name, a postal address and a VAT number. The builder throws `AnafValidationError` when the name or the VAT number is missing, the VAT number has no country prefix, a Romanian address has no ISO 3166-2:RO county code, or the supplier is not a VAT payer.
- `Party.contactName`: the contact point name (BT-41 for the seller, BT-56 for the buyer), written as `cac:Contact/cbc:Name`.
- `ReceivedInvoice.notes`: every invoice note (BT-22) of a received document, in document order. Empty when the document has none.
- `ReceivedInvoice.supplierContact` and `customerContact`: the name, telephone and email of the seller and buyer contact groups, or `null`.
- `ReceivedInvoice.taxRepresentative`: the name, VAT number and address of the seller tax representative, or `null`.
- The parser reads all of these from UBL and from CII documents.

## [2.0.5] - 2026-11-01

### Added

- `AnafCompanyResult.fullDetails`: the full ANAF v9 answer for each company in `data`, as ANAF sent it and in the same order. It carries what `AnafCompanyData` leaves out: `iban`, `fax`, `act`, `organFiscalCompetent`, `statusRO_e_Factura`, the VAT periods, the VAT-on-collection and split-VAT registers, the inactive dates and both addresses.

### Fixed

- `AnafCompanyFullDetails.inregistrare_scop_Tva.perioade_TVA` is an array of periods, as ANAF v9 sends it. The type said a single object. Code that read it as an object must read the array.
- `AnafCompanyFullDetails.date_generale.data_inreg_Reg_RO_e_Factura?` is typed. ANAF v9 sends it.

## [2.0.4] - 2026-11-01

### Added

- `AnafCompanyData.registrationDate`, `registrationStatus`, `legalForm`, `organizationForm` and `ownershipForm`: the registration date, registration status and legal-form fields ANAF already sends in `date_generale` (`data_inregistrare`, `stare_inregistrare`, `forma_juridica`, `forma_organizare`, `forma_de_proprietate`). Absent when ANAF sends none or an empty string.
- `AnafCompanyResult.efacturaRegistryError`: `{ message, statusCode? }`, set when the e-Factura registry call failed. The company data is still returned, without `efacturaRegistry`. Before, the failure was dropped silently. A registry 404 that lists the CUI in `notFound` is still `{ registered: false }` and not an error.

## [2.0.3] - 2026-11-01

### Fixed

- e-Factura registry: a 404 answer whose body lists the CUI in `notFound` now gives `efacturaRegistry: { registered: false }`. Before, the SDK treated it as a failed request and left the field out, so no company outside the registry was ever reported as not registered.

## [2.0.2] - 2026-10-31

### Added

- `AnafCompanyData.inactive`: whether ANAF lists the company as fiscally inactive (`stare_inactiv.statusInactivi`). Absent when the answer has no such field.

## [2.0.1] - 2026-10-30

### Fixed

- The SDK builds with TypeScript 5.9: `EfacturaToolsClient` wraps uploaded Buffers in a `Uint8Array` before creating the `Blob`. The uploaded bytes are unchanged.

## [2.0.0] - 2026-10-30

### Breaking

- `batchGetCompanyData` rejects more than 100 CUIs per call. Callers batch their own requests.
- A CUI string must be digits with an optional `RO` prefix. Inputs like `"12abc"` are rejected.
- `AnafApiResponse.notFound` is `number[]`.

### Added

- **`batchGetCompanyData(vatCodes, options?)`** takes `{ date?, includeEfacturaRegistry? }`.
  `date` (`YYYY-MM-DD`) is sent to ANAF instead of today's local date.
  `includeEfacturaRegistry: false` sends only the PlatitorTvaRest v9 request, without the
  parallel e-Factura registry request.
- `AnafCompanyData.caenCode`: the main CAEN code (`date_generale.cod_CAEN`).
- `AnafCompanyResult.notFound`: the CUIs ANAF did not find, also when none were found
  (ANAF then answers HTTP 404).
- `AnafCompanyResult.statusCode`, `retryAfter` and `retryable` on a failed lookup.
  `retryable` is `true` for 429, 5xx, timeouts and network errors.
- `AnafSdkError.statusCode` and `AnafSdkError.retryAfter` on every HTTP error from the SDK.

### Changed

- `batchGetCompanyData` rejects more than 100 CUIs (the ANAF limit) instead of sending them.
- A CUI must be 2 to 10 digits with an optional `RO` prefix, which may be followed by spaces
  (`"RO 123"`). `"12abc"` is now invalid instead of being read as `12`.
- `enrichMessagesWithCompanyData` throws for more than 100 unique emitters.

### Fixed

- `AnafApiResponse.notFound` is `number[]`, the shape ANAF sends.

## [1.7.0] - 2026-09-21

### Added

- **`parseReceivedInvoice(xml)`** — parses a received e-Factura document (UBL 2.1
  `Invoice`/`CreditNote` or CII `CrossIndustryInvoice`) into a flat
  `ReceivedInvoice` header plus its `ReceivedInvoiceLine[]` source lines. Pairs
  with `downloadDocumentXml` to turn a download into typed data:

  ```typescript
  const xml = await client.downloadDocumentXml(status.idDescarcare);
  const invoice = parseReceivedInvoice(xml);
  invoice.totalAmount; // '119.00' — an exact decimal string, never a number
  ```

  Every monetary and quantity fact is returned as the exact decimal string the
  document published, so nothing passes through float representation. The parser
  refuses to guess: unreadable amounts, dates and currencies come back as `null`
  instead of coerced values, malformed line facts are reported in
  `sourceLineDiagnostics` while the line is kept, and an ambiguous VAT total
  throws. `documentKind` distinguishes invoice, credit note and corrective
  (384) documents, keeping an unrecognized UNTDID 1001 code verbatim, and
  `pdfStandard` reports which converter (`FACT1`/`FCN`) the document needs.
  Every header field is nullable and must be checked by the caller.

  The five predefined XML entities and decimal/hex character references
  (`&#259;`, `&#x103;` — how Romanian diacritics usually arrive) are decoded,
  exactly one level deep. General and DTD entity expansion stays disabled for
  these supplier-authored documents: an undefined or declared entity reference
  passes through verbatim, and a document declaring an external entity
  (`<!ENTITY x SYSTEM ...>`, even unreferenced) or naming an element with a
  reserved JavaScript property name (`__proto__`, `constructor`) is refused
  with `AnafXmlParsingError`. The size ceiling is measured in bytes of UTF-8.

- **`AnafAmbiguousTaxTotalError`** — thrown when a received document carries
  several VAT totals and none of them uniquely matches the document currency.
  Extends `AnafValidationError`.

- Amounts and line quantities accept the full XSD `decimal` lexical space that
  UBL and CII declare (`+119.00`, `.5`, `5.`) and are returned canonically —
  leading `+` dropped, empty integer part filled (`.5` → `0.5`), trailing `.`
  dropped (`5.` → `5`) — with every published digit preserved, so `007.50`
  stays `007.50`. Exponents, grouping separators and other non-decimal forms
  are still rejected rather than guessed at.

- New exported types: `ReceivedInvoice`, `ReceivedInvoiceLine`,
  `ReceivedSupplierAddress`.

### Fixed

- **`extractInvoiceXml`** now recognises `CrossIndustryInvoice` as an invoice
  root. A CII document arriving in an archive alongside another non-signature
  XML could previously lose the selection to that other entry.

### Changed

- `fast-xml-parser` is now a runtime dependency of the SDK (it backs the
  received-invoice parser).
- **`engines.node` is now `>=20.0.0`** (was `>=14.0.0`). The declared floor no
  longer matched reality: the workspace already requires Node 20, the publish
  workflow builds on Node 24, and the dependency tree needs Node 16 at minimum.
  The equally stale `engines.npm` entry was dropped.

## [1.6.0] - 2026-09-05

### Added

- **`EfacturaClient.downloadDocumentXml(downloadId)`** — downloads a document and
  returns the invoice XML unwrapped from ANAF's ZIP archive, which holds the
  invoice plus a detached `semnatura_*.xml` signature. Mirrored on the
  `AnafEfacturaClient` facade. Pairs with `convertXmlToPdf` to turn a download
  into a PDF without unzipping by hand:

  ```typescript
  const xml = await client.downloadDocumentXml(status.idDescarcare);
  const pdf = await client.convertXmlToPdf(xml, 'FACT1');
  ```

- **`readZipEntries` / `extractInvoiceXml`** exported for callers that already
  hold an archive. The reader is dependency-free — it walks the central
  directory and inflates with `node:zlib` — so nothing new is added to the
  bundles that inline this SDK.

  `extractInvoiceXml` selects the invoice by root element (`Invoice` or
  `CreditNote`, namespace prefix ignored) rather than by position, so an archive
  carrying an extra document alongside the invoice still yields the invoice.
  It rejects ZIP64, encrypted entries, unsupported compression methods, and
  archives whose central directory does not match its declared bounds, and caps
  a single decompressed entry at 64 MB.

## [1.5.1] - 2026-08-06

### Fixed

- Document-level allowances/charges no longer collapse VAT breakdown groups
  that share a category but differ in rate (e.g. Romania's 21% and 11%, both
  category `S`). Tax groups are now keyed by the (category, percent) pair, so
  a mixed-rate invoice with a document discount emits one `cac:TaxSubtotal`
  per rate. Additionally, an allowance whose category matches several line
  rates without an explicit `taxPercent` now throws instead of silently
  inheriting the first rate.

## [1.5.0] - 2026-08-04

### Added

- **`InvoiceInput.invoiceTypeCode`** — optional invoice type code (BT-3),
  emitted as `cbc:InvoiceTypeCode`. Accepts the CIUS-RO subset of UNTDID 1001:
  `'380'` (commercial invoice), `'384'` (corrective invoice), `'389'`
  (self-billed invoice), `'751'` (invoice information for accounting purposes).
  Any other value is rejected locally with an `AnafValidationError` naming the
  allowed codes — instead of an opaque schematron rejection from ANAF after
  upload.

  ```typescript
  builder.generateInvoiceXml({
    // ...
    invoiceTypeCode: '751', // omit for the default '380'
  });
  ```

  Backwards compatible: when omitted, the type code defaults to `'380'` and the
  emitted XML is byte-identical to previous versions.

## [1.4.0] - 2026-06-16

### Added

- **`InvoiceInput.billingReference`** — an optional reference to a preceding
  invoice (BG-3 / BT-25, BT-26), emitted as `cac:BillingReference` /
  `cac:InvoiceDocumentReference` at its UBL 2.1 slot (after `cac:InvoicePeriod`,
  before the parties). `cbc:IssueDate` (BT-26) is omitted when the referenced
  invoice's issue date is not supplied.

  ```typescript
  // Storno (reversal) of invoice PA-2026-00042: a single −1 × 100 @ 19% line.
  builder.generateInvoiceXml({
    // ...
    lines: [{ description: 'Storno servicii', quantity: -1, unitPrice: 100, taxPercent: 19 }],
    billingReference: { invoiceId: 'PA-2026-00042', issueDate: '2026-05-10' },
  });
  ```

- **Corrective ("storno") invoice support.** When a `billingReference` is
  present the document is treated as corrective: negative line **quantities**
  are allowed (so the line nets out as a reversal), the `cbc:PayableAmount`
  zero-clamp is skipped (the total is legitimately negative), and the prepaid
  upper-bound guard is bypassed. The item net price `cac:Price/cbc:PriceAmount`
  stays non-negative (EN16931 BR-27) — the reversal sign lives on the quantity,
  never on the price. The `cbc:InvoiceTypeCode` remains `'380'` (this is not a
  credit note). A zero quantity is still rejected in every mode.

  Normal (non-corrective) invoices — those without a `billingReference` — are
  completely unchanged: the emitted XML, totals, and validation behaviour are
  byte-identical to previous versions.

### Fixed

- **UBL-CR-480** — document-level `AllowanceCharge` entries no longer emit
  `cbc:TaxExemptionReasonCode` inside their `cac:TaxCategory`, which ANAF rejects
  via schematron rule `UBL-CR-480`. The exemption reason (BT-121) remains where
  it is valid, on `cac:TaxTotal/cac:TaxSubtotal/cac:TaxCategory`. This affected
  only allowances/charges resolving to an exempt-style category (`O` for non-VAT
  suppliers, or an inherited `E`/`Z`/`AE` line group); standard-rated (`S`)
  allowances were never affected, which is why the rejection hit ~1% of invoices.

## [1.3.2] - 2026-05-29

### Added

- **`InvoiceInput.documentAllowanceCharges`** — document-level allowances
  (discounts) and charges (extra fees), emitted as `cac:AllowanceCharge`
  children of `cac:Invoice` per UBL 2.1 / CIUS-RO. This is the canonical way
  to express things like voucher discounts on a kiosk receipt — previously
  callers tried to encode them as negative-priced `InvoiceLine` entries,
  which is invalid UBL and rejected by the SDK's `unitPrice >= 0`
  validation.

  ```typescript
  // 50 RON service, 45 RON voucher discount, customer pays 5 RON.
  builder.generateInvoiceXml({
    // ...
    lines: [{ description: 'Wash', quantity: 1, unitPrice: 50, taxPercent: 0 }],
    documentAllowanceCharges: [
      { chargeIndicator: false, amount: 45, reason: 'Voucher' },
    ],
    prepaidAmount: 5, // → PayableAmount = 0
  });
  ```

  Each allowance/charge carries a `TaxCategory` (inherited from the lines
  when they share a single category, or explicit via `taxCategoryId` +
  `taxPercent`). `LegalMonetaryTotal` is recomputed accordingly:
  `TaxExclusiveAmount = LineExtension − AllowanceTotal + ChargeTotal`, and
  the matching `cac:TaxSubtotal` taxable base is adjusted to satisfy
  BR-CO-17 / BR-DEC-19. `cbc:AllowanceTotalAmount` (BT-107) and
  `cbc:ChargeTotalAmount` (BT-108) are emitted when non-zero.

  Defaults that minimize caller pain:
  - `reasonCode` defaults to `'95'` (Discount) for allowances and `'ZZZ'`
    (Mutually defined) for charges.
  - `taxCategoryId` / `taxPercent` are inherited from the lines' single tax
    group; an `AnafValidationError` is thrown if the lines have mixed
    categories and the allowance doesn't disambiguate.
  - Non-VAT suppliers (`isSupplierVatPayer: false`) coerce every
    allowance/charge to category `'O'` with the matching
    `VATEX-EU-O` exemption code, mirroring how line tax categories are
    coerced.

  Validation: each entry must have `amount > 0` and a non-empty `reason`.

  Backwards compatible: omitting the field (or passing `[]`) produces XML
  byte-identical to v1.3.1.

## [1.3.0] - 2026-05-28

### Added

- **`InvoiceInput.paymentMeansCode`** — override the hardcoded `31` (SEPA credit
  transfer) with any UN/ECE 4461 code (`10` cash, `48` bank card, `30` credit
  transfer, etc.). Backwards compatible: when omitted and `paymentIban` is set,
  defaults to `31` to preserve the old behaviour. When `paymentMeansCode` is set
  without `paymentIban`, the `<cac:PaymentMeans>` block is still emitted but
  with no `<cac:PayeeFinancialAccount>` — the right shape for cash and card
  payments captured at a POS / kiosk.
- **`InvoiceInput.prepaidAmount`** — emit `<cbc:PrepaidAmount>` inside
  `<cac:LegalMonetaryTotal>` and auto-recompute `<cbc:PayableAmount>` as
  `TaxInclusiveAmount − PrepaidAmount`, satisfying CIUS-RO rule BR-CO-25.
  A fully-paid invoice (e.g. cash at kiosk) therefore renders with
  `PayableAmount = 0.00`. Rejected at build time if `prepaidAmount > grandTotal`
  (with a 1-cent rounding tolerance) or if it is negative.
- Validated end-to-end against the live ANAF test-mode validator
  (`EfacturaToolsClient.validateXml`) — a fully-prepaid cash invoice returns
  `valid: true`.

## [1.2.0] - 2026-05-08

### Fixed

- **Binary downloads no longer corrupted.** ANAF returns invoice ZIP archives
  with `Content-Type: application/zip`, which the HTTP layer was routing
  through `response.text()` and UTF-8-decoding into garbage bytes.
  `EfacturaClient.downloadDocument()` now consistently returns intact binary
  data.

### Changed

- **`EfacturaClient.downloadDocument()` and `AnafEfacturaClient.downloadDocument()`
  now return `Promise<Buffer>` instead of `Promise<string>`.** The previous
  string return was always corrupted bytes, so no working consumer could have
  relied on it; this is a type-level cleanup of a broken contract. Callers
  should write the buffer straight to disk (or pipe it).
- **`HttpClient.parseResponse` now defaults to `arrayBuffer()` and only
  decodes text for known text content types** (`text/*`, `application/xml`,
  `application/*+xml`, `application/x-www-form-urlencoded`). JSON detection
  is unchanged. This is a fail-closed posture: a future ANAF endpoint that
  returns a new binary content-type will surface as `ArrayBuffer` instead of
  silently corrupting bytes via `text()`.

## [1.0.0] - 2025-01-25

### Added

#### Core Features
- **Complete ANAF e-Factura API Integration**
  - OAuth2 authentication with automatic token refresh
  - Certificate-based authentication support (USB tokens, smart cards)
  - Document upload (standard and B2C)
  - Upload status checking and document download
  - Message listing with pagination and filtering
  - XML validation with FACT1 and FCN standards
  - PDF conversion with and without validation

#### UBL XML Generation
- **UBL 2.1 Invoice Builder** compliant with Romanian CIUS-RO specification
- Support for multiple VAT rates and tax categories
- Automatic tax calculation and grouping
- Proper XML encoding and character escaping
- Comprehensive validation for all invoice components
- Support for empty invoices and zero-value lines
- Decimal precision handling for financial calculations

#### HTTP Client Architecture
- **Native Fetch Implementation** replacing Axios
- Custom `HttpClient` with timeout support via AbortController
- Automatic status code checking and error handling
- Response type parsing (JSON, text, ArrayBuffer)
- Built-in development logging
- Reduced bundle size by ~13KB

#### Error Handling
- **Custom Error Types**:
  - `AnafValidationError` for input validation failures
  - `AnafApiError` for API-related errors
  - `AnafAuthenticationError` for authentication issues
- Comprehensive error messages with context
- Proper error propagation and handling

#### Validation & Utilities
- **Robust Input Validation**
  - Parameter validation for all API methods
  - Enum validation for document standards and filters
  - File type validation for signature verification
  - Date formatting utilities for ANAF API compatibility
- **tryCatch Utility** for consistent error handling
- **XML Parsing** with proper attribute handling

#### Testing Infrastructure
- **Comprehensive Test Suite** (94 tests total)
  - Unit tests for all core functionality (70 passing)
  - Integration tests with OAuth flow simulation
  - UBL builder tests with edge cases
  - Mock system with realistic API responses
- **Test Coverage** with 80% threshold for all metrics
- **Performance Tests** for XML generation efficiency

#### Developer Experience
- **Full TypeScript Support** with comprehensive type definitions
- **ESLint & Prettier** configuration for code quality
- **Jest** testing framework with coverage reporting
- **TypeDoc** documentation generation
- **Multiple Build Targets** (CommonJS, ESM, TypeScript declarations)

### Technical Specifications

#### Dependencies
- `date-fns` ^3.6.0 - Date manipulation utilities
- `qs` ^6.11.2 - Query string parsing
- `xml2js` ^0.6.2 - XML parsing
- `xmlbuilder2` ^3.1.1 - XML generation

#### Compatibility
- **Node.js** >= 14.0.0
- **NPM** >= 6.0.0
- **TypeScript** ^5.3.3
- **Modern Browsers** with fetch support

#### Build Outputs
- **CommonJS** (`dist/index.js`) - Node.js compatibility
- **ES Modules** (`dist/index.esm.js`) - Modern bundlers
- **TypeScript Declarations** (`dist/index.d.ts`) - Type support

### Documentation
- Comprehensive README with setup instructions
- API documentation with examples
- OAuth2 flow documentation
- UBL invoice generation examples
- Integration test examples

### Performance
- **Fast XML Generation**: 100 simple invoices in <1 second
- **Large Invoice Support**: 100-line invoices in <500ms
- **Lightweight Bundle**: Reduced size with native fetch
- **Memory Efficient**: Proper resource cleanup

### Security
- **OAuth2 Best Practices** with PKCE support
- **Certificate Authentication** for enhanced security
- **Input Sanitization** and validation
- **Secure Token Storage** recommendations

---

## Future Releases

### Planned Features
- Batch document processing
- Webhook support for status notifications
- Additional document standards (CII, CN)
- Enhanced error recovery mechanisms
- Performance optimizations
- Additional validation rules

---

## Contributing

Please read our contributing guidelines and ensure all tests pass before submitting pull requests.

## License

This project is licensed under the MIT License - see the LICENSE file for details.
