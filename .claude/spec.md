# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

FoundationUITools is a Swift Package Manager (SPM) library that provides cross-platform UI components for displaying waveform data. The project builds on SwiftCrossUI for cross-platform support and includes components that work on both macOS (using SwiftUI) and Linux (using SwiftCrossUI).

## Essential Commands

### Building and Running
```bash
# Build the project in release mode
make build
# or: swift build -c release

# Run the demo application
make run
# or: swift run

# Clean build artifacts
make clean
```

### Testing
```bash
# Run tests (excludes netcat tests by default)
make test
# or: swift test --no-parallel

# Run specific netcat client integration tests
make test-netcat-client-only

# Run specific netcat server integration tests
make test-netcat-server-only
```

### Code Formatting
```bash
# Format all source and test code
make format

# Uses swift-format with config in .swift-format.json
# - 4 spaces indentation
# - 120 character line length
# - Specific formatting rules defined in .swift-format.json
```

### Package Management
```bash
# Update package dependencies
make update-packages

# Generate mermaid dependency diagram
make mermaid
```

### Version Management
```bash
# Show current version from git tag
make version

# Bump version numbers (creates and pushes git tag)
make bump-patch   # 1.2.3 → 1.2.4
make bump-minor   # 1.2.3 → 1.3.0
make bump-major   # 1.2.3 → 2.0.0
```

## Architecture

### Platform-Specific Component Design

The project uses a dual-implementation pattern to support both native macOS and cross-platform rendering:

1. **BaseWaveformChart** (`spm/Sources/FoundationUITools/BaseWaveformChart.swift`)
   - macOS-only implementation using SwiftUI
   - Uses standard SwiftUI primitives (Path, GeometryReader, SwiftUI.Color)
   - Supports gestures (drag, magnification) for cursor positioning and zoom
   - Conditionally compiled with `#if os(macOS)`

2. **XUIBaseWaveformChart** (`spm/Sources/FoundationUITools/XUIBaseWaveformChart.swift`)
   - Cross-platform implementation using SwiftCrossUI
   - Works on both macOS and Linux
   - Uses SwiftCrossUI primitives (custom Shape implementations with nonisolated path methods)
   - Different gesture handling (slider-based cursor instead of drag gestures)
   - Manually unrolls some ForEach loops due to SwiftCrossUI rendering limitations (see comment at line 275)

### Key Architectural Patterns

**Waveform Rendering:**
- Both chart implementations normalize waveform data to fit chart dimensions
- Support multiple overlaid waveforms with automatic color assignment
- Use striding (maxPointsToRender = 1000) to reduce rendering complexity for large datasets
- Apply vertical padding (10% of chart height) to prevent edge clipping

**SwiftCrossUI Limitations Workarounds:**
- ForEach in ZStack contexts may render as VStack, so waveform overlays are manually composed (lines 279-302 in XUIBaseWaveformChart.swift)
- Custom Shape structs must have `nonisolated func path(in bounds:)` signatures
- Limited to 8 waveforms maximum in XUIBaseWaveformChart due to manual composition

### Demo Application Structure

The demo app (`spm/Sources/FoundationUIDemo/`) uses platform-conditional compilation:

- **Entry point** (`FoundationUIDemoApp.swift`): Switches between SwiftCrossUI and SwiftUI based on platform
- **macOS view** (`macOS/FoundationUIDemoRootViewM.swift`): Full-featured tabbed interface with waveform generators, file I/O, and statistics
- **Linux view** (`Linux/FoundationUIDemoRootViewL.swift`): Simplified demo showing basic waveform chart functionality

### Dependencies

Core dependencies from Package.swift:
- **spmFoundationTools**: Provides FoundationTypes (DoubleWaveform1D data structures)
- **swift-cross-ui**: Cross-platform UI framework (SwiftCrossUI, DefaultBackend)
- **depermaid**: Generates mermaid dependency diagrams

### Data Type: DoubleWaveform1D

The central data type (from FoundationTypes) represents time-series waveform data:
- `values: [Double]`: Sample values
- `dt: Double`: Time delta between samples
- `t0: PrecisionTimestamp?`: Optional start timestamp
- Computed properties: `sampleCount`, `duration`, `samplingFrequency`, `mean`, `rms`, `minimum`, `maximum`
- JSON serialization support via `toJSONString()`, `toJSONData()`, `from(jsonData:)`, `load(from:)`

## Development Guidelines

### When Adding New UI Components

1. Decide if the component needs cross-platform support:
   - macOS-only: Use SwiftUI in `#if os(macOS)` blocks
   - Cross-platform: Use SwiftCrossUI, test on both macOS and Linux

2. For SwiftCrossUI components:
   - Custom shapes require `nonisolated func path(in bounds: Path.Rect) -> Path`
   - Avoid ForEach in ZStack contexts; compose views manually if needed
   - Test cursor/interaction patterns with sliders rather than gestures

3. Follow the established pattern:
   - Create separate files for platform-specific implementations
   - Use descriptive prefixes (e.g., "XUI" for SwiftCrossUI components)

### Code Style

- Indentation: 4 spaces (enforced by swift-format)
- Line length: 120 characters
- Use swift-format before committing: `make format`
- File-scoped declarations should be private (enforced by swift-format rule)

### Testing

- Tests are in `spm/Tests/FoundationUIToolsTests/`
- Use `--no-parallel` flag for test execution
- Netcat integration tests are opt-in via environment variables (`RUN_NETCAT_CLIENT_TESTS`, `RUN_NETCAT_SERVER_TESTS`)

### Git Workflow

- Primary branch: `dev`
- No main branch configured (see `git status` output)
- Use makefile version bump commands to create and push version tags
- `make checkGitClean` verifies working directory is clean before tagging
