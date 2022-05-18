This is the documentation wiki for the MaCoCu project.

Here we list the software involved in the bilingual and monolingual data release performed on April 2022.

- MaCoCu crawler: https://github.com/macocu/MaCoCu-crawler
  - Web crawler used to retrieve documents from the Internet
- Bitextor: https://github.com/bitextor/bitextor/releases/tag/macocu-data-1
  - Pipeline that aligns monolingual crawled documents into bitexts 
- Bifixer: https://github.com/bitextor/bifixer
  - Tool to fix bitexts and tag near-duplicates for removal
- Bicleaner AI: https://github.com/bitextor/bicleaner-ai (models used: https://github.com/bitextor/bicleaner-ai-data/releases/tag/v1.0)
  - Tool that aims at detecting noisy sentence pairs in a parallel corpus
- Monotextor: https://github.com/bitextor/monotextor/releases/tag/v1.0
  - Pipeline that processes monolingual crawled documents
- Monofixer: https://github.com/bitextor/bifixer#monofixer
  - Tool to fix segments and tag near-duplicates for removal
- Monocleaner: https://github.com/bitextor/monocleaner
  - Tool that aims to detect disfluent sentences in a monolingual corpus
- ROAM: https://github.com/bitextor/biroamer
  - Utility that will help you to ROAM (Random Omit Anonymize and Mix) your corpus. 
- American/British English variant classifier: https://github.com/macocu/American-British-variety-classifier
  - A minimalistic spelling- and vocabulary-based American-vs-British variety classifier.
- DSI classification: https://github.com/macocu/DSI
  - Tools for DSI classification tasks in MaCoCu project
- Translation direction detection: ----