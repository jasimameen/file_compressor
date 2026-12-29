# File Compressor

A Flutter app that compresses text files on Android with **Huffman coding written from scratch** in Dart, no compression library.

<img src="docs/images/home.png" width="240" alt="Home screen: pick a file, then compress it">

## How it works

1. Pick a text file.
2. The app builds a Huffman tree from how often each character appears.
3. It writes the encoded file and the key that is needed to decode it again.

An LZW encoder and decoder are in the code too, but are not connected to the app yet.

## Where to look

| Path | What is in it |
|---|---|
| [`lib/core/controllers/huffman`](lib/core/controllers/huffman) | The Huffman tree, encoder and decoder |
| [`lib/core/controllers/lzw`](lib/core/controllers/lzw) | The LZW encoder and decoder |
| [`lib/features`](lib/features) | Picking files and compressing, in clean-architecture layers with BLoC |

## Run it

```bash
flutter pub get
flutter run
```

Built in 2022 and 2023 as a learning project. Text files only.
