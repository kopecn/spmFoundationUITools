# Foundation UI Tools for Swift

KISS


## Project Layout

```mermaid
flowchart TD
    FoundationUIDemo([FoundationUIDemo])-->DefaultBackend[[DefaultBackend]]
    FoundationUIDemo([FoundationUIDemo])-->FoundationUITools
    FoundationUIDemo([FoundationUIDemo])-->SwiftCrossUI[[SwiftCrossUI]]
    FoundationUITools-->DefaultBackend[[DefaultBackend]]
    FoundationUITools-->FoundationTypes[[FoundationTypes]]
    FoundationUITools-->SwiftCrossUI[[SwiftCrossUI]]
    FoundationUIToolsTests{{FoundationUIToolsTests}}-->FoundationUITools
```