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

## Tech Stack
- **Language:** C++ (STL)
- **Concepts:** Data Structures & Algorithms, Geospatial Calculations, File I/O, Modular Design
