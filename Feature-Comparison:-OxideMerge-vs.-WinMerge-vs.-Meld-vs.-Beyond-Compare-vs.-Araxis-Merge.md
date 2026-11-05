# Feature Comparison: OxideMerge vs. WinMerge vs. Meld vs. Beyond Compare vs. Araxis Merge

**Reference:** [OxideMerge GitHub](https://github.com/kuopinghsu/OxideMerge) (repository version reviewed: 0.9.8, November 5, 2026)

**Legend:** ✅ Documented support · ◐ Partial, edition-dependent, or limited · ❌ Not supported or not documented

> **Important:** This is a documentation- and source-structure-based feature comparison, not a hands-on correctness or performance benchmark. A checkmark does not imply feature parity, and absence of documentation is not proof that a feature is impossible. Some three-way and advanced functions require paid editions of commercial products.

## 1. Platform and General Features

| Feature | OxideMerge | WinMerge | Meld | Beyond Compare | Araxis Merge |
|---|:---:|:---:|:---:|:---:|:---:|
| Windows | ✅ | ✅ | ✅ | ✅ | ✅ |
| macOS | ✅ | ❌ | ◐ | ✅ | ✅ |
| Linux | ✅ | ❌ | ✅ | ✅ | ❌ |
| Open source | ✅ | ✅ | ✅ | ❌ | ❌ |
| Free to use | ✅ | ✅ | ✅ | ❌ | ❌ |
| Portable execution | ✅ | ✅ | ◐ | ✅ | ◐ |
| Dark / Light theme | ✅ | ✅ | ✅ | ✅ | ✅ |
| Multiple languages | ✅ | ✅ | ✅ | ✅ | ◐ |
| Command-line interface | ✅ | ✅ | ✅ | ✅ | ✅ |
| File manager integration | ✅ | ✅ | ✅ | ✅ | ✅ |

## 2. File and Text Comparison

| Feature | OxideMerge | WinMerge | Meld | Beyond Compare | Araxis Merge |
|---|:---:|:---:|:---:|:---:|:---:|
| Two-way file comparison | ✅ | ✅ | ✅ | ✅ | ✅ |
| Three-way file comparison | ✅ | ✅ | ✅ | ✅ | ✅ |
| Three-way merge | ✅ | ✅ | ✅ | ✅ | ✅ |
| Side-by-side comparison | ✅ | ✅ | ✅ | ✅ | ✅ |
| Inline / unified differences | ✅ | ✅ | ✅ | ✅ | ✅ |
| Word-level differences | ✅ | ✅ | ✅ | ✅ | ✅ |
| Moved block detection | ✅ | ✅ | ◐ | ✅ | ✅ |
| Syntax highlighting | ✅ | ✅ | ✅ | ✅ | ✅ |
| Inline editing | ◐ | ✅ | ✅ | ✅ | ✅ |
| Undo / Redo | ✅ | ✅ | ✅ | ✅ | ✅ |
| Search and replace | ✅ | ✅ | ✅ | ✅ | ✅ |
| Ignore whitespace | ✅ | ✅ | ✅ | ✅ | ✅ |
| Ignore case | ✅ | ✅ | ✅ | ✅ | ✅ |
| Ignore comments | ✅ | ✅ | ◐ | ✅ | ✅ |
| Regex-based ignore rules | ✅ | ✅ | ✅ | ✅ | ✅ |
| Manual alignment points | ✅ | ✅ | ◐ | ✅ | ✅ |
| Synchronized scrolling | ✅ | ✅ | ✅ | ✅ | ✅ |
| Aligned row layout | ✅ | ✅ | ✅ | ✅ | ✅ |
| Bookmarks | ✅ | ✅ | ❌ | ✅ | ✅ |
| Conflict marker resolution | ✅ | ✅ | ✅ | ✅ | ✅ |

## 3. Folder Comparison and Synchronization

| Feature | OxideMerge | WinMerge | Meld | Beyond Compare | Araxis Merge |
|---|:---:|:---:|:---:|:---:|:---:|
| Two-way folder comparison | ✅ | ✅ | ✅ | ✅ | ✅ |
| Three-way folder comparison | ✅ | ✅ | ✅ | ✅ | ✅ |
| Recursive comparison | ✅ | ✅ | ✅ | ✅ | ✅ |
| Folder filters | ✅ | ✅ | ✅ | ✅ | ✅ |
| Content-based comparison | ✅ | ✅ | ✅ | ✅ | ✅ |
| Copy between folders | ✅ | ✅ | ✅ | ✅ | ✅ |
| Folder synchronization | ✅ | ✅ | ◐ | ✅ | ✅ |
| Mirror synchronization | ✅ | ✅ | ❌ | ✅ | ◐ |
| Update-only synchronization | ✅ | ✅ | ◐ | ✅ | ◐ |
| Synchronization preview | ✅ | ✅ | ◐ | ✅ | ✅ |
| Rename / move detection | ✅ | ◐ | ◐ | ✅ | ◐ |
| Stale-file revalidation | ✅ | ◐ | ❌ | ◐ | ◐ |
| Recovery journal | ✅ | ❌ | ❌ | ◐ | ◐ |
| Rollback on synchronization failure | ✅ | ◐ | ❌ | ◐ | ◐ |
| Three-way folder merge | ✅ | ✅ | ◐ | ✅ | ✅ |
| Remote folder comparison | ❌ | ◐ | ❌ | ✅ | ◐ |
| FTP / SFTP | ❌ | ◐ | ❌ | ✅ | ❌ |
| Cloud storage integration | ❌ | ❌ | ❌ | ✅ | ❌ |

## 4. Specialized File Formats

| Feature | OxideMerge | WinMerge | Meld | Beyond Compare | Araxis Merge |
|---|:---:|:---:|:---:|:---:|:---:|
| Binary comparison | ✅ | ✅ | ❌ | ✅ | ✅ |
| Hex viewer | ✅ | ✅ | ❌ | ✅ | ✅ |
| Binary editing | ✅ | ◐ | ❌ | ◐ | ◐ |
| Image comparison | ✅ | ✅ | ❌ | ✅ | ✅ |
| Image overlay | ✅ | ✅ | ❌ | ✅ | ✅ |
| Image difference view | ✅ | ✅ | ❌ | ✅ | ✅ |
| CSV / TSV comparison | ✅ | ✅ | ◐ | ✅ | ◐ |
| Table cell editing | ✅ | ◐ | ❌ | ✅ | ◐ |
| Key-based row matching | ✅ | ◐ | ❌ | ✅ | ❌ |
| Numeric tolerance | ✅ | ◐ | ❌ | ✅ | ◐ |
| PDF text comparison | ✅ | ◐ | ❌ | ✅ | ✅ |
| Word DOCX comparison | ✅ | ◐ | ❌ | ✅ | ✅ |
| Excel XLSX comparison | ✅ | ◐ | ❌ | ✅ | ✅ |
| Office layout fidelity | ◐ | ◐ | ❌ | ◐ | ◐ |
| ELF binary structure comparison | ✅ | ◐ | ❌ | ◐ | ❌ |
| HTML / web page comparison | ✅ | ✅ | ◐ | ✅ | ✅ |
| ZIP / TAR / 7z comparison | ✅ | ✅ | ❌ | ✅ | ◐ |
| Edit and save inside archives | ❌ | ◐ | ❌ | ✅ | ◐ |

## 5. Structured and Semantic Comparison

| Feature | OxideMerge | WinMerge | Meld | Beyond Compare | Araxis Merge |
|---|:---:|:---:|:---:|:---:|:---:|
| JSON structural comparison | ✅ | ◐ | ❌ | ◐ | ◐ |
| XML structural comparison | ✅ | ◐ | ❌ | ◐ | ◐ |
| YAML structural comparison | ✅ | ◐ | ❌ | ◐ | ◐ |
| TOML structural comparison | ✅ | ◐ | ❌ | ◐ | ◐ |
| Aligned tree viewer | ✅ | ❌ | ❌ | ◐ | ◐ |
| Key-based array matching | ✅ | ❌ | ❌ | ◐ | ❌ |
| Structural move detection | ✅ | ❌ | ❌ | ◐ | ◐ |
| XPath-style search | ✅ | ❌ | ❌ | ❌ | ◐ |
| Semantic three-way merge | ✅ | ❌ | ❌ | ◐ | ◐ |
| Source-linked tree navigation | ✅ | ❌ | ❌ | ◐ | ◐ |
| Structure-aware folder comparison | ✅ | ❌ | ❌ | ◐ | ❌ |

## 6. Reports, Review, and Automation

| Feature | OxideMerge | WinMerge | Meld | Beyond Compare | Araxis Merge |
|---|:---:|:---:|:---:|:---:|:---:|
| HTML report | ✅ | ✅ | ◐ | ✅ | ✅ |
| PDF report | ✅ | ◐ | ❌ | ◐ | ✅ |
| XML report | ✅ | ◐ | ❌ | ✅ | ✅ |
| CSV summary | ✅ | ✅ | ❌ | ✅ | ◐ |
| Patch generation | ✅ | ✅ | ✅ | ✅ | ✅ |
| Patch application | ✅ | ✅ | ✅ | ✅ | ◐ |
| Saved comparison projects | ✅ | ✅ | ◐ | ✅ | ✅ |
| Review comments | ✅ | ◐ | ❌ | ◐ | ✅ |
| Per-change review decisions | ✅ | ❌ | ❌ | ◐ | ◐ |
| Portable review workspace | ✅ | ◐ | ❌ | ✅ | ✅ |
| Merge verification | ✅ | ◐ | ◐ | ◐ | ◐ |
| Release comparison summary | ✅ | ❌ | ❌ | ◐ | ◐ |
| Potential change-impact analysis | ✅ | ❌ | ❌ | ❌ | ❌ |
| Batch / scripted comparison | ✅ | ✅ | ◐ | ✅ | ✅ |
| Saved automation jobs | ✅ | ◐ | ❌ | ✅ | ◐ |

## 7. Version Control Integration

| Feature | OxideMerge | WinMerge | Meld | Beyond Compare | Araxis Merge |
|---|:---:|:---:|:---:|:---:|:---:|
| Git difftool | ✅ | ✅ | ✅ | ✅ | ✅ |
| Git mergetool | ✅ | ✅ | ✅ | ✅ | ✅ |
| Compare Git revisions | ✅ | ✅ | ✅ | ✅ | ✅ |
| Git folder comparison | ✅ | ✅ | ◐ | ✅ | ✅ |
| Subversion integration | ◐ | ✅ | ✅ | ✅ | ✅ |
| Mercurial integration | ◐ | ✅ | ✅ | ✅ | ✅ |
| Perforce integration | ◐ | ✅ | ✅ | ✅ | ✅ |

## Sources

- [OxideMerge repository](https://github.com/kuopinghsu/OxideMerge)
- [OxideMerge README](https://github.com/kuopinghsu/OxideMerge/blob/main/README.md)
- [WinMerge](https://winmerge.org/)
- [Meld](https://meldmerge.org/)
- [Beyond Compare](https://www.scootersoftware.com/)
- [Araxis Merge](https://www.araxis.com/merge/)

**Caution:** Competitor capabilities and licensing editions may evolve. Validate edition-specific and ambiguous entries against current vendor documentation before publishing as a marketing claim.
