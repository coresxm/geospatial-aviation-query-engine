# Geospatial Aviation Query Engine (C++)

A modular C++ application built to parse, index, filter, and persist queries across **70,000+ global airport records**.

> **Note:** Source code and raw dataset files are kept private because this project was developed as assessed university coursework. Happy to walk through the architecture, data structure choices, and trade-offs during an interview.

## Overview
Built to explore fast lookup and geospatial distance calculations on a large structured dataset without external database dependencies.

## Key Features
- Parses and loads 70,000+ structured airport records into memory
- Uses STL hash-based containers (`std::unordered_map`) for fast exact-key lookups
- Computes great-circle distances using the **Haversine formula**
- Supports filtering and query persistence across runs

## Architecture
```mermaid
flowchart LR
    A["Airport Dataset (70k+ records)"] --> B["Parser & Validator"]
    B --> C["Hash Index (std::unordered_map)"]
    C --> D["Query Engine (Filter & Haversine)"]
    D --> E["CLI Output"]
    D --> F["Saved Query Persistence"]
```

## Design Trade-offs
- **Hash map vs. linear scan:** Indexing records with `std::unordered_map` instead of scanning a `std::vector` linearly reduces exact-key lookups from $O(n)$ to $O(1)$ average time, trading modest extra memory for noticeably faster querying across 70,000+ records.
- **File-backed query persistence:** Storing saved queries in flat files removes external DB setup overhead while keeping the 3-tier layout easy to extend later.

## Demo

Startup menu:

<img width="589" height="270" alt="Screenshot 2026-12-24 at 06 13 22" src="https://github.com/user-attachments/assets/dbe18a7e-74dc-4914-846d-a4d7fe3a8147" />


Advanced Options:

<img width="603" height="172" alt="Screenshot 2026-12-24 at 06 14 51" src="https://github.com/user-attachments/assets/5b581378-259a-4a9e-9c7a-fff23bccf5a4" />


Entity Scanner Within Radius (Using Haversine Formula):

<img width="517" height="362" alt="Screenshot 2026-12-24 at 06 21 04" src="https://github.com/user-attachments/assets/f452bf0e-a9b0-4218-8625-b86dad9d8c92" />


## Tech Stack
- **Language:** C++ (STL)
- **Concepts:** Data Structures & Algorithms, Geospatial Calculations, File I/O, Modular Design
