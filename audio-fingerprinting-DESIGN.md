# Audio Fingerprinting System - Design Document

## Executive Summary

This project implements an **Audio Fingerprinting System** in C++ that generates unique digital fingerprints from audio files (WAV and MP3 formats). The system uses a custom **Cooley-Tukey Fast Fourier Transform (FFT)** algorithm to analyze audio frequencies and create compact, comparable signatures for audio content identification.

### Key Features

- **Custom FFT Implementation**: Cooley-Tukey algorithm for O(n log n) frequency analysis
- **Multi-format Support**: WAV and MP3 file processing
- **Unique Fingerprints**: Generates comparable audio signatures
- **Modular Architecture**: Separated concerns (FFT, audio processing, fingerprinting)
- **Extensible Design**: Easy to add new audio formats and storage backends

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    AUDIO FINGERPRINTING SYSTEM                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐ │
│  │  Audio File │───▶│ Audio Reader│───▶│ Audio Processor     │ │
│  │ (WAV/MP3)   │    │ (WAV/MP3)   │    │ (Preprocessing)     │ │
│  └─────────────┘    └─────────────┘    └──────────┬──────────┘ │
│                                                    │            │
│  ┌─────────────────────────────────────────────────▼──────────┐ │
│  │              FFT ANALYSIS (Cooley-Tukey)                   │ │
│  │  • Convert time domain to frequency domain                │ │
│  │  • Extract spectral features                             │ │
│  │  • O(n log n) complexity                                 │ │
│  └─────────────────────────────────────────────────┬──────────┘ │
│                                                    │            │
│  ┌─────────────────────────────────────────────────▼──────────┐ │
│  │           FINGERPRINT GENERATOR                            │ │
│  │  • Extract peaks from spectrogram                         │ │
│  │  • Create hash signatures                                 │ │
│  │  • Store/compare fingerprints                             │ │
│  └───────────────────────────────────────────────────────────┘ │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Core Components

### 1. FFT Module (`src/fft/`)

**Purpose**: Implements the Cooley-Tukey Fast Fourier Transform algorithm

**Algorithm**: 
- **Type**: Radix-2 Decimation-in-Time (DIT) FFT
- **Complexity**: O(n log n) vs O(n²) for DFT
- **Input**: Time-domain audio samples
- **Output**: Frequency-domain magnitude spectrum

**Class**: `CooleyTukeyFFT`
```cpp
class CooleyTukeyFFT {
public:
    CooleyTukeyFFT(int size);  // Must be power of 2
    void execute(std::vector<std::complex<double>>& data);
};
```

**How Cooley-Tukey Works**:
1. Divide: Split N-point DFT into two N/2-point DFTs
2. Conquer: Recursively compute smaller DFTs
3. Combine: Merge results using twiddle factors (roots of unity)

**Mathematical Basis**:
```
X[k] = Σ x[n] * e^(-2πi * k * n / N)

Cooley-Tukey exploits symmetry:
X[k] = E[k] + e^(-2πi * k / N) * O[k]
X[k + N/2] = E[k] - e^(-2πi * k / N) * O[k]

Where E = even indices, O = odd indices
```

---

### 2. Audio Processing Module (`src/audio/`)

**Purpose**: Load and preprocess audio files

**Class**: `AudioProcessor`
```cpp
class AudioProcessor {
public:
    bool loadAudioFile(const std::string& filePath);
    std::vector<float> getAudioSamples() const;
    void generateFingerprint();
};
```

**Processing Pipeline**:
1. **Load**: Read WAV/MP3 file into memory
2. **Decode**: Convert compressed audio to PCM samples
3. **Normalize**: Scale samples to [-1.0, 1.0] range
4. **Windowing**: Apply Hanning/Hamming window to reduce spectral leakage
5. **Segmentation**: Split into overlapping frames (e.g., 4096 samples)

**Preprocessing Steps**:
```
Raw Audio → Decode → Normalize → Window → FFT Input
    ↓          ↓          ↓          ↓
  WAV/MP3    PCM      Float     Framed
```

---

### 3. Fingerprint Generator (`src/fingerprint/`)

**Purpose**: Convert FFT output to compact, comparable fingerprints

**Class**: `FingerprintGenerator`
```cpp
class FingerprintGenerator {
public:
    std::vector<std::string> generateFingerprints(const std::vector<float>& audioData);
    void saveFingerprints(const std::string& filename, 
                         const std::vector<std::string>& fingerprints);
};
```

**Fingerprinting Algorithm**:

1. **Spectrogram Creation**:
   - Apply FFT to overlapping windows
   - Create time-frequency representation
   - Log-scale the magnitudes (dB)

2. **Peak Detection**:
   - Find local maxima in spectrogram
   - Use threshold to filter noise
   - Peaks are robust to noise/distortion

3. **Constellation Map**:
   - Create sparse representation from peaks
   - Similar to star constellation (hence the name)
   - Reduces data while keeping key features

4. **Hash Generation**:
   - Pair peaks to create combinatorial hashes
   - Hash = (f1, f2, Δt) where f1,f2 are frequencies, Δt is time delta
   - Compact 32-bit or 64-bit hashes

**Why This Works**:
- **Robust**: Peaks survive compression, noise, EQ changes
- **Compact**: 1000x reduction in data size
- **Comparable**: Hamming distance or exact match for identification

---

### 4. Audio Readers (`src/utils/`)

**WAV Reader**:
- Parses RIFF/WAVE format
- Supports PCM, IEEE float
- Handles various sample rates (44.1kHz, 48kHz, etc.)
- Multi-channel to mono conversion

**MP3 Reader**:
- Uses decoder library (e.g., minimp3, mpg123)
- Converts compressed MP3 to PCM samples
- Handles variable bit rates

---

## Implementation Details

### FFT Implementation

**File**: `src/fft/cooley_tukey_fft.cpp`

```cpp
void CooleyTukeyFFT::execute(std::vector<std::complex<double>>& data) {
    // Bit-reversal permutation
    // Recursive or iterative FFT
    // Combine results with twiddle factors
}
```

**Key Considerations**:
- Input size must be power of 2
- Bit-reversal reordering for in-place computation
- Complex number operations using `std::complex`

### Audio Fingerprinting Pipeline

```
┌─────────┐   ┌──────────┐   ┌─────────┐   ┌──────────┐   ┌───────────┐
│  Audio  │──▶│  Decode  │──▶│  Frame  │──▶│   FFT    │──▶│  Spectro- │
│  File   │   │   to PCM │   │  (4096) │   │          │   │   gram    │
└─────────┘   └──────────┘   └─────────┘   └──────────┘   └─────┬─────┘
                                                                  │
┌───────────┐   ┌──────────┐   ┌──────────┐                     │
│  Matching │◀──│   Hash   │◀──│   Peak   │◀────────────────────┘
│  (Lookup) │   │ Generate │   │  Detect  │
└───────────┘   └──────────┘   └──────────┘
```

### Window Function

**Hanning Window** (to reduce spectral leakage):
```cpp
w[n] = 0.5 * (1 - cos(2πn / (N-1)))
```

Applied before FFT to minimize edge discontinuities.

---

## Project Structure

```
audio-fingerprinting/
├── src/
│   ├── main.cpp                      # Entry point
│   ├── fft/
│   │   ├── cooley_tukey_fft.cpp     # FFT implementation
│   │   └── cooley_tukey_fft.h       # FFT header
│   ├── audio/
│   │   ├── audio_processor.cpp      # Audio loading
│   │   └── audio_processor.h        # Audio processor header
│   ├── fingerprint/
│   │   ├── fingerprint_generator.cpp # Fingerprint logic
│   │   └── fingerprint_generator.h   # Fingerprint header
│   └── utils/
│       ├── wav_reader.cpp           # WAV file parser
│       ├── wav_reader.h             # WAV header
│       ├── mp3_reader.cpp           # MP3 decoder wrapper
│       └── mp3_reader.h             # MP3 header
├── CMakeLists.txt                   # Build configuration
└── README.md                        # Basic documentation
```

---

## Build Instructions

```bash
# Clone repository
cd /Users/adwaiy/dev/audio-fingerprinting

# Create build directory
mkdir build && cd build

# Configure with CMake
cmake ..

# Build
make

# Run
./audio-fingerprinting
```

**Dependencies**:
- CMake 3.10+
- C++14 compatible compiler (GCC, Clang, MSVC)
- MP3 decoder library (optional, e.g., minimp3)

---

## Usage Example

```cpp
// Load audio file
AudioProcessor processor;
if (processor.loadAudioFile("song.mp3")) {
    // Get samples
    auto samples = processor.getAudioSamples();
    
    // Generate fingerprints
    FingerprintGenerator generator;
    auto fingerprints = generator.generateFingerprints(samples);
    
    // Save to file
    generator.saveFingerprints("song.fp", fingerprints);
}
```

---

## Future Enhancements

### Short Term
1. **Redis Integration**: Store fingerprints in Redis for fast lookup
2. **Real-time Processing**: Stream audio and fingerprint in real-time
3. **More Formats**: Add FLAC, AAC, OGG support
4. **Database Backend**: PostgreSQL/MySQL for fingerprint storage

### Long Term
1. **Machine Learning**: Neural network for better feature extraction
2. **Cloud Scale**: Distributed fingerprinting system
3. **Mobile App**: iOS/Android audio recognition
4. **Video Sync**: Fingerprint video soundtracks

---

## Algorithm Complexity

| Operation | Complexity | Notes |
|-----------|-----------|-------|
| DFT | O(n²) | Naive implementation |
| FFT (Cooley-Tukey) | O(n log n) | Current implementation |
| Peak Detection | O(n) | Linear scan |
| Hash Generation | O(k) | k = number of peaks |
| **Total** | **O(n log n)** | Dominated by FFT |

---

## Comparison with Shazam

| Aspect | This Project | Shazam |
|--------|--------------|--------|
| Algorithm | Custom FFT + Peaks | Patented (spectrogram + peaks) |
| Database | Local files | Cloud (millions of songs) |
| Speed | Seconds | Milliseconds |
| Accuracy | Good for exact matches | Handles noise/distortion |
| Scale | Single machine | Global distributed system |

This is an educational implementation demonstrating core concepts.

---

## Key Learning Resources

### FFT & Signal Processing
- **The Scientist and Engineer's Guide to DSP**: https://www.dspguide.com/
- **Cooley-Tukey FFT**: https://en.wikipedia.org/wiki/Cooley%E2%80%93Tukey_FFT_algorithm
- **3Blue1Brown FFT Video**: https://www.youtube.com/watch?v=spUNpyF58BY

### Audio Fingerprinting
- **Shazam Paper**: "An Industrial-Strength Audio Search Algorithm" (Wang, 2003)
- **Chromaprint**: https://acoustid.org/chromaprint (open-source alternative)
- **DejaVu**: https://github.com/worldveil/dejavu (Python implementation)

### C++ & Audio
- **PortAudio**: Audio I/O library
- **FFmpeg**: Comprehensive audio/video processing
- **libsndfile**: Audio file reading/writing

---

## Technical Decisions

### Why Cooley-Tukey FFT?
- Most widely used FFT algorithm
- In-place computation saves memory
- Divide-and-conquer is cache-friendly

### Why Peak-Based Fingerprints?
- Robust against noise and compression
- Survives EQ changes and distortion
- Compact representation

### Why C++?
- Performance-critical (real-time audio)
- Fine control over memory
- Portability across platforms

---

## Status: Implementation Complete ✅

- ✅ Cooley-Tukey FFT implementation
- ✅ WAV file reading
- ✅ MP3 file reading
- ✅ Audio preprocessing
- ✅ Fingerprint generation
- ✅ File I/O for fingerprints
- ⚠️ Redis integration (planned)
- ⚠️ Real-time processing (planned)

**Next Steps**: Integrate with Redis for production-ready fingerprint matching at scale.
