# 📝 Text File Analyzer

## 📌 Project Overview

A lightweight, command-line Python tool built to inspect, parse, and extract structured insights from plain-text documents.🔍 About the ProjectDocuScan is an interactive console utility designed to automate routine text processing and document auditing tasks. Instead of manually scanning large .txt files, users can run automated metrics, extract embedded contact information via pattern matching, safeguard files with instant backups, and generate timestamped audit logs.

🎯 Core ObjectivesDocument Inspection: Safely read and render the raw contents of any target .txt file in the console.Data Preservation: Duplicate source files into a dedicated backup copy prior to processing.Structural Metrics: Compute exact line counts, word totals, and character lengths (inclusive of whitespace).Lexical Normalization: Extract a case-insensitive, alphabetically sorted vocabulary of unique terms.Frequency Profiling: Tabulate occurrence counts across the entire document and highlight the top 5 most common words.Targeted Keyword Lookup: Query the text for specific terms and return exact occurrence counts.Regex Pattern Extraction: Scan unstructured text to isolate and list valid email addresses.Timestamped Logging: Compile all metrics and extracted patterns into a formatted report.txt file stamped with the execution date and time.

🧰 Built WithCore Language: Python 3.xStandard Library Modules:re (Regular expression pattern matching)datetime (Execution timestamp generation)shutil / File I/O (Safe file duplication and stream handling)Error Handling: try-except blocks for missing files and invalid inputs

📁 Repository StructurePlaintextDocuScan-Text-Utility/
│
├── main.py              # Interactive CLI loop and user prompt routing
├── text_analysis.py     # Object-oriented text parsing and regex logic
├── sample.txt           # Sample input document for testing
├── backup.txt           # Auto-generated safety copy of the source file
├── report.txt           # Exported summary log with execution timestamp
└── README.md            # Project documentation

⚡ Functional ModulesOptionModuleDescription1View DocumentPrints the full contents of the loaded text file to the terminal.2Create BackupCopies the original file contents into backup.txt without altering the source.3Compute MetricsOutputs total lines, words, and character count (including spaces and line breaks).4Extract VocabularyNormalizes text to lowercase and lists all distinct words in alphabetical order.5Frequency BreakdownMaps every word to its occurrence count and ranks the top 5 most frequent terms.6Keyword SearchPrompts for a target word and returns how many times it appears in the file.7Harvest EmailsUses regex patterns to detect and list all email addresses embedded in the text.8Export Audit ReportWrites all computed stats, frequencies, and extracted emails to report.txt with a timestamp.

🚀 Quick Start1. PrerequisitesVerify that Python 3 is installed on your machine (python --version). No external third-party pip packages are required.2. Clone or DownloadDownload the project files and open the DocuScan-Text-Utility directory in VS Code or your preferred terminal.3. Execute the ScriptRun the main entry point from your terminal:Bashpython main.py

4. Load a Target FileWhen prompted, enter the filename you wish to inspect:PlaintextEnter target file path: sample.txt
🖥️ Console InterfacePlaintext======================================
   DOCUSCAN: TEXT & PATTERN UTILITY
======================================
 [1] View Document Contents
 [2] Create File Backup
 [3] Compute Line, Word & Char Metrics
 [4] List Unique Words (A-Z)
 [5] View Word Frequencies & Top 5
 [6] Search Specific Keyword
 [7] Extract Email Addresses (Regex)
 [8] Export Timestamped Report
 [0] Exit Utility
======================================

🧪 Example WalkthroughSample Input (sample.txt):PlaintextPython is easy. Python is powerful.
Contact: info@example.com
My email is student@gmail.com.
Expected Output Highlights:Metrics: 3 Lines | 13 Words | 96 CharactersKeyword Query (python): Found 2 occurrences (case-insensitive)Extracted Emails: ['info@example.com', 'student@gmail.com']Top Frequent Terms: python (2), is (2), followed by remaining distinct wordsAudit Log (report.txt): Automatically saved with header timestamp (e.g., Generated on: 2026-12-05 09:49:00)

🧠 Programming Concepts AppliedObject-Oriented Design: Encapsulating file state and analysis methods inside reusable Python classes.Modular Architecture: Separating user interface prompts (main.py) from core parsing algorithms (text_analysis.py).Data Structures: Leveraging sets for deduplication, dictionaries for frequency mapping, and lists for ordered sorting.Regular Expressions: Constructing pattern rules to reliably parse email syntax from unstructured strings.Defensive File I/O: Managing file streams safely and catching FileNotFoundError or permission exceptions gracefully.📌 Project MetadataProject Title: DocuScan: Python Text & Pattern UtilityLanguage: Python 3 (Standard Library)Category: File Processing & Automation Mini-Project
