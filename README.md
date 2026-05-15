# 📦 File Compressor & Decompressor

A C++ console application that compresses and decompresses text files using two classic lossless compression algorithms: **Huffman Coding** and **LZ78 (LZW-style)**. It also maintains a persistent history of all operations with sorting and searching capabilities.

---

## ✨ Features

- **Huffman Compression** — Variable-length prefix coding based on character frequencies
- **LZ78 Compression** — Dictionary-based compression using linked list pairs
- **Lossless Decompression** — Fully restores original text from compressed binary files
- **Compression History** — Logs every operation with compression ratios to `History.txt`
- **Sorting Algorithms** — Sort history by compression ratio using Quick Sort, Selection Sort, or Insertion Sort
- **Search Algorithms** — Binary search by ID, linear search by filename or operation type

---

## 🗂️ Project Structure

```
├── compressionDecompression.cpp   # Main source file (all logic)
├── History.txt                    # Auto-generated operation log
├── myfile.txt                     # Sample input file (AI essay)
├── hello.txt                      # Sample input file (detective article)
├── myfile--huffman                # Huffman-compressed binary of myfile.txt
├── myfile--lzw                    # LZW-compressed binary of myfile.txt
├── hello--huffman                 # Huffman-compressed binary of hello.txt
├── hello--lzw                     # LZW-compressed binary of hello.txt
├── myfile--huffman-to-txt.txt     # Decompressed output (Huffman)
├── myfile--lzw-to-txt.txt         # Decompressed output (LZW)
├── hello--lzw-to-txt.txt          # Decompressed output (LZW)
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- A C++ compiler supporting C++11 or later (e.g., `g++`, MinGW on Windows)

### Compile

```bash
g++ -std=c++11 -o compressionDecompression compressionDecompression.cpp
```

### Run

```bash
./compressionDecompression        # Linux / macOS
compressionDecompression.exe      # Windows
```

---

## 🖥️ Menu Options

| Option | Description |
|--------|-------------|
| 1 | View original `.txt` file content |
| 2 | Compress a file using **Huffman** algorithm |
| 3 | Decompress a Huffman-compressed file |
| 4 | View decompressed Huffman file content |
| 5 | Compress a file using **LZW** algorithm |
| 6 | Decompress an LZW-compressed file |
| 7 | View decompressed LZW file content |
| 8 | View compression history (unsorted) |
| 9 | Sort history by compression ratio |
| 10 | Search history by ID (binary search) |
| 11 | Linear search (by filename or operation type) |
| 0 | Exit |

---

## 📊 Sample Compression Results

| File | Algorithm | Compression Ratio |
|------|-----------|-------------------|
| `myfile.txt` | Huffman | ~41.4% |
| `myfile.txt` | LZW | ~13.9% |
| `hello.txt` | Huffman | ~33.8% |
| `hello.txt` | LZW | ~-2.9% (file too small) |

> **Note:** LZW performs poorly on small files because the dictionary overhead outweighs the savings. It shines on larger, repetitive inputs.

---

## 🔧 How It Works

### Huffman Coding
1. Counts character frequencies in the input file
2. Builds a min-heap priority queue of `HuffmanNode`s
3. Merges nodes bottom-up to construct the Huffman tree
4. Assigns binary codes (0/1) based on tree traversal
5. Encodes the text to a bitstring and writes it to a binary file along with the frequency table (needed for decoding)
6. Decodes by rebuilding the same tree from the stored frequency table

### LZ78 Compression
1. Scans input and builds a dictionary of seen substrings
2. Outputs `(index, nextChar)` pairs using a linked list
3. Saves pairs as binary: 2 bytes for index + 1 byte for character
4. Decodes by reconstructing the dictionary entry by entry

### History & Data Structures
- History is stored as a **singly linked list** of `historyNode` objects
- Sorting is done on a **deep copy** so the original insertion order is preserved
- **Quick Sort**, **Selection Sort**, and **Insertion Sort** are all implemented on the linked list
- **Binary search** is performed on an ID-sorted copy of the list
- **Linear search** filters by filename or operation type

---

## 📁 Binary File Format

### Huffman (`.--huffman`)
```
[7 bytes]  Header: "huffman"
[4 bytes]  Number of unique characters
[5 bytes each] Frequency table entries: (char, frequency)
[1 byte]   Number of valid bits in last byte
[N bytes]  Encoded bit data
```

### LZW (`.--lzw`)
```
[3 bytes]  Header: "lzw"
[3 bytes each] Compressed pairs: (uint16_t index, char nextChar)
```

---

## ⚠️ Known Limitations

- Huffman heap is statically sized to 1000 nodes (sufficient for standard ASCII text)
- LZW dictionary uses `uint16_t` indices (max 65535 unique entries)
- Designed for plain `.txt` files; binary file inputs are not supported

---

## 📄 License

This project is for educational purposes. Feel free to use, modify, and share.
