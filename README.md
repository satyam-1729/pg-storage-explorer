# pg-storage-explorer

A CLI tool to inspect and visualize PostgreSQL storage pages.

This project aims to make PostgreSQL internal storage structures
(heap pages, index pages, etc.) visible and understandable
through structured parsing and terminal visualization.

---

## Features (v0.1)

- Parse PostgreSQL heap page header
- Parse line pointers (ItemIdData)
- Display free space boundaries
- ASCII memory layout visualization
- ANSI color terminal output

---

## Example Usage

```bash
./pg-storage-explorer --file page.dat --type heap