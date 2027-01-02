[Contents](../../README.md) · [Introduction](introduction.md) →

<a id="sec_document_control"></a>

# Document Control

<a id="tbl-0-1"></a>



Table 0.1: Document control

| Field | Value |
|:---|:---|
| Title | Data Architecture Handbook |
| Subtitle | Stores, Platforms and Resilience |
| Author | Franz César Castro Cuba |
| Approver and maintainer | Franz César Castro Cuba |
| Version | 1.2.0 |
| Status | Released |
| Date | January 2027 |
| Language | English |
| License | Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) |
| Scope | The Data Architect Role, Chapters <a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">1</a>–<a href="../chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures">23</a>, Conclusions, Appendices <a href="../appendices/appendix-a-worked-data-architecture-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">I</a> and References |
| Companion works | The architecture, security and AI trilogies, and the sibling data books, *Data Governance Handbook* and *Data Engineering Handbook*; all are cross-referenced rather than repeated |
| Review cycle | At least every six months, and whenever a referenced standard, regulation or product family changes materially |



<a id="B_sec_version_history_manuscr_812837511f"></a>

#### Version History

<a id="tbl-0-2"></a>



Table 0.2: Version history

| Version | Date | Summary of changes |
|:---|:---|:---|
| 1.2.0 | January 2027 | Figures and study edition: the 141 figures share one book look (grey boxes, one blue key box, bold titles over grey detail, about 9 pt text, boxes fitted to their text); 9 are drawn as DiagramForge types such as steps, cycles, timelines, bars and before-after; 47 figures that only repeated headings now carry the facts of their sections, 10 figures that contradicted their text are corrected, and no figure text prints below 8 pt. Each chapter gets a full-page reference card and a practice box, the book gets a study page and reading paths by role, and the new <a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">Appendix I</a> answers the 115 review questions. The 216 chapter tables are numbered and captioned. Origin seal on every release file (toolkit 0.54.0). |
| 1.1.2 | December 2026 | Shared library refreshed after the review of 2026-12-29: corrected source records (titles, editions, years and citations) and glossary definitions are taken into the references, the further reading and the glossary. |
| 1.1.1 | December 2026 | Corrections after the review of December 2026: Chapters <a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">1</a>, <a href="../chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lakes-hadoop">12</a> and <a href="../chapters/ch22-data-operations-observability.md#sec-data-operations-observability">22</a> and their figures were corrected and completed (four workloads, four views, links to EA 6.2 and SA 9, stream consumer lag, burn-rate alerts, GDPR duties, current market entries). The retailer’s facts now match the library: 109 SQL and 51 Spark Hadoop jobs, the franchise shops’ late feed, the marketplace business’s warehouse and the order platform’s recovery times. |
| 1.1.0 | December 2026 | Shared library: the references, the further reading and the glossary are generated from the shared records of the handbook library, and the standards, laws and market products named in the text are linked to those records. Every chapter was reviewed: <a href="../chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data">Chapter 17</a> cites NIST IR 8547 as final, Chapters <a href="../chapters/ch08-time-series-search-ledger-and-in-memory-stores.md#sec-time-series-search-ledger-memory">8</a>, <a href="../chapters/ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai">20</a> and <a href="../chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage">21</a> use the Gemini Enterprise Agent Platform names that replaced Vertex AI, and <a href="../chapters/ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products">Chapter 15</a> names Google Cloud Knowledge Catalog, formerly Dataplex Universal Catalog; the links to the companion cases point at the Data Architecture case site (toolkit 0.53.0). |
| 1.0.1 | December 2026 | Links within the data trilogy: 43 references to chapters of the *Data Governance Handbook* and *Data Engineering Handbook* become links. The link lock is refreshed, so the sections that the companion case site develops show the line “Developed as a case”. No other text changes. |
| 1.0.0 | December 2026 | First edition: front matter, Chapters <a href="../chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations">1</a>–<a href="../chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures">23</a> in five parts, Conclusions, Appendices <a href="../appendices/appendix-a-worked-data-architecture-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-h-glossary.md#sec_app_h">H</a> and References, written to the standard handbook profile with the omnichannel retailer reference scenario |



<a id="B_sec_maintenance_and_contrib_3ec98f394d"></a>

#### Maintenance and Contributions

The handbook follows a single-maintainer model: the maintainer is the author and final approver of all changes. Substantive changes, including the maintainer’s own, also require an independent review record before approval. The reviewer must not be the author.

- **Minor corrections**, such as typographical errors, broken references and formatting, are integrated directly.
- **Substantive changes** are published as proposals open for comments and are reviewed independently before approval.
- **Contributions** from data architects, engineers and other practitioners are welcome as proposals with a short rationale and supporting sources. They are accepted under the same CC BY-SA 4.0 license.

Each release is recorded in the version history. A minor version adds or corrects content without changing the structure. A major version changes the structure or the reference scenario.

Statements that depend on a standard, regulation, product or study name it, so that they can be rechecked when it changes. Database engines, cloud services and their licences change within months. The text reflects the state of December 2026, which includes:

- The SQL standard ISO/IEC 9075:2023, including Part 16 on property graph queries, and the graph query language standard ISO/IEC 39075:2024 (GQL).
- The storage security standard ISO/IEC 27040:2024.
- The European Data Act, Regulation (EU) 2023/2854, applicable since September 2025, with switching charges for data processing services phased out by January 2027.
- The licence changes of several database and search engines since 2018, and the open-source forks that followed them.
- Market examples of products in dated tables, each marked “as of December 2026”.

<a href="../appendices/appendix-g-standards-and-specifications.md#sec_app_g">Appendix G</a> lists every standard, framework and regulation with the chapters that use it.

<a id="B_sec_authenticity_of_this_ed_f96d9d071a"></a>

#### Authenticity of This Edition

Every file of a released edition (PDF, Word, EPUB, Markdown, the HTML and source archives and their checksums) carries an origin seal: a build-provenance attestation that GitHub records when the release workflow builds the file from the repository’s commit. The seal shows that the file came from the book’s repository and has not been changed since. To check a downloaded file, run `gh attestation verify book.pdf --repo cesarcastrocuba/handbook-data-architecture` with the GitHub CLI; the checksums in `SHA256SUMS.txt` check the bytes without it. The seal proves origin and integrity; it is not a legal signature and does not restrict copying, which the licence below allows.

<a id="B_sec_license_and_usage_notic_7443dd232c"></a>

#### License and Usage Notice

© 2026 Franz César Castro Cuba. This work is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0). It may be shared and adapted, including commercially, provided that appropriate credit is given and adaptations are distributed under the same license. License text: creativecommons.org/licenses/by-sa/4.0. Code samples and build scripts in the repository are licensed under the MIT License.

This handbook is a professional reference. It is not legal, regulatory, audit or contractual advice. Numeric targets and examples are illustrative and describe a fictitious company. Standards, frameworks, bodies of knowledge and product names cited are the property of their respective owners. Products appear only as labelled examples in dated tables, never as recommendations. ISO and IEC standards are the property of their publishers.

---

[Contents](../../README.md) · [Introduction](introduction.md) →
