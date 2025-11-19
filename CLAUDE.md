# CLAUDE.md - AI Assistant Guide for Ouch

This document provides a comprehensive guide for AI assistants working on the Ouch codebase.

## Project Overview

**Ouch** (Obvious Unified Compression Helper) is a command-line utility for compressing and decompressing files across various formats. It's written in Rust and focuses on:
- Ease of use with intuitive CLI
- Great error messages and user feedback
- Fast performance with parallel compression support
- Accessibility features
- No runtime dependencies (for static builds)

**Repository**: https://github.com/ouch-org/ouch
**License**: MIT
**Current Version**: 0.5.1
**Rust Edition**: 2021

## Supported Formats

| Format | Extensions | Compression | Decompression | Notes |
|--------|-----------|-------------|---------------|-------|
| Tar | `.tar` | ✓ | ✓ | Archive format |
| Zip | `.zip` | ✓ | ✓ | In-memory limitation |
| 7zip | `.7z` | ✓ | ✓ | In-memory limitation |
| Gzip | `.gz` | ✓ | ✓ | Parallel compression |
| XZ/LZMA | `.xz`, `.lzma` | ✓ | ✓ | |
| Bzip2 | `.bz`, `.bz2` | ✓ | ✓ | |
| LZ4 | `.lz4` | ✓ | ✓ | |
| Snappy | `.sz` | ✓ | ✓ | Parallel compression |
| Zstd | `.zst` | ✓ | ✓ | |
| RAR | `.rar` | ✗ | ✓ | Optional feature, license restrictions |

Tar aliases: `tgz`, `tbz`, `tbz2`, `tlz4`, `txz`, `tlzma`, `tsz`, `tzst`

## Codebase Structure

```
ouch/
├── src/
│   ├── main.rs              # Entry point, error handling
│   ├── cli/
│   │   ├── mod.rs
│   │   └── args.rs          # Clap CLI argument definitions
│   ├── commands/
│   │   ├── mod.rs           # Command routing and validation
│   │   ├── compress.rs      # Compression implementation
│   │   ├── decompress.rs    # Decompression implementation
│   │   └── list.rs          # Archive listing implementation
│   ├── archive/
│   │   ├── mod.rs
│   │   ├── tar.rs           # Tar format handling
│   │   ├── zip.rs           # Zip format handling
│   │   ├── sevenz.rs        # 7z format handling
│   │   ├── rar.rs           # RAR decompression
│   │   └── rar_stub.rs      # RAR stub when feature disabled
│   ├── utils/
│   │   ├── mod.rs
│   │   ├── colors.rs        # Terminal color output
│   │   ├── formatting.rs    # Output formatting utilities
│   │   ├── fs.rs            # Filesystem operations
│   │   ├── question.rs      # User prompts and interaction
│   │   └── file_visibility.rs # Hidden/gitignore file handling
│   ├── accessible.rs        # Accessibility mode implementation
│   ├── check.rs             # Pre-flight validation checks
│   ├── error.rs             # Error types and handling
│   ├── extension.rs         # File extension parsing and format detection
│   ├── list.rs              # Archive listing helpers
│   └── macros.rs            # Utility macros (info!, warning!, etc.)
├── tests/
│   ├── integration.rs       # Integration tests
│   ├── ui.rs               # UI/snapshot tests (uses insta)
│   ├── mime.rs             # MIME type detection tests
│   ├── utils.rs            # Test utilities
│   ├── data/               # Test data files
│   └── snapshots/          # Insta snapshot files
├── build.rs                # Build script (generates completions & man pages)
├── Cargo.toml              # Dependencies and features
├── Cross.toml              # Cross-compilation configuration
├── rustfmt.toml            # Code formatting rules
└── .github/
    └── workflows/
        └── build-and-test.yml  # CI/CD pipeline

```

## Key Architectural Patterns

### 1. Command Flow
```
main() → run() → CliArgs::parse_and_validate_args() → commands::run()
```

### 2. Format Detection
- Extensions parsed from output filename (compress) or input filename (decompress)
- Format chaining supported (e.g., `.tar.gz.xz`)
- MIME type fallback detection for files without extensions
- Manual format override via `--format` flag

### 3. Error Handling
- Custom `Error` and `FinalError` types in `error.rs`
- Rich error messages with context
- Clean file removal on compression failure

### 4. User Interaction
- `QuestionPolicy` enum controls prompts (yes/no/ask)
- `FileVisibilityPolicy` for hidden/gitignore filtering
- Accessibility mode reduces visual noise
- Quiet mode suppresses non-error output

## Development Workflow

### Prerequisites
- Rust stable (for testing)
- Rust nightly (for formatting with unstable features)
- Cross (for cross-compilation, optional)

### Common Commands

```bash
# Build
cargo build
cargo build --release

# Generate completions and man pages
OUCH_ARTIFACTS_FOLDER=artifacts cargo build

# Run tests
cargo test                    # All tests
cargo test --test integration # Integration tests only
cargo test -- ui             # UI tests only

# Code quality
cargo +stable clippy -- -D warnings  # Linting (must pass)
cargo +nightly fmt               # Format code
cargo +nightly fmt -- --check    # Check formatting

# Update snapshot tests
cargo insta review           # Review all snapshots
cargo insta review -- ui     # Review UI snapshots only
```

### Testing Strategy

1. **Unit Tests**: Located within source files using `#[cfg(test)]`
2. **Integration Tests**: `tests/integration.rs` - End-to-end CLI testing
3. **UI Tests**: `tests/ui.rs` - Snapshot tests using `insta` crate
4. **MIME Tests**: `tests/mime.rs` - Format detection tests

### Feature Flags

```toml
default = ["use_zlib", "use_zstd_thin", "unrar"]
use_zlib = ["flate2/zlib", "gzp/deflate_zlib", "zip/deflate-zlib"]
use_zstd_thin = ["zstd/thin"]
unrar = ["unrar"]  # Optional, non-free
```

## Code Style Guidelines

### Formatting (rustfmt.toml)
- Max line width: 120 characters
- Unix newlines
- Reorder imports and modules
- Group imports: StdExternalCrate
- Use try shorthand (`?` operator)
- Use field init shorthand

### Naming Conventions
- Follow standard Rust conventions (snake_case, CamelCase)
- Descriptive error messages in user-facing strings
- Use `EscapedPathDisplay` for displaying paths in errors

### Error Messages
- Should be helpful and actionable
- Include context about what went wrong and why
- Suggest solutions when possible
- Use colors for emphasis (via `utils::colors`)

## CI/CD Pipeline

### Build Matrix
- **Platforms**: Linux (gnu/musl), Windows (gnu/msvc), macOS
- **Architectures**: x86_64, aarch64, armv7
- **Feature combinations**: All permutations of feature flags tested

### CI Checks (must pass)
1. `cargo +stable test` on all platforms
2. `cargo +stable clippy -- -D warnings`
3. `cargo +nightly fmt -- --check`
4. `cargo +nightly build --release`

### Cross-Compilation
- Uses `cross` tool for ARM and musl targets
- Configuration in `Cross.toml`
- RUSTFLAGS and build env vars passed through

## Making Changes

### Adding a New Feature
1. **Before coding**: Open an issue to discuss the feature
2. **Implementation**: Write code following style guidelines
3. **Testing**: Add relevant tests (unit, integration, or snapshot)
4. **Documentation**: Update help text in `cli/args.rs` if CLI changes
5. **Changelog**: Add entry to `CHANGELOG.md`
6. **PR**: Ensure all CI checks pass

### Adding a New Compression Format
1. Add format enum variant to `extension.rs::CompressionFormat`
2. Add extension(s) to `SUPPORTED_EXTENSIONS`
3. Implement compression/decompression in `archive/` module
4. Add format detection logic in `extension.rs`
5. Update `commands/compress.rs` and `commands/decompress.rs`
6. Add integration tests
7. Update README supported formats table

### Updating UI Tests
When output format changes:
```bash
cargo insta test      # Generate new snapshots
cargo insta review    # Review changes
# Commit approved snapshots
```

## Important Implementation Details

### Buffer Size
- `BUFFER_CAPACITY = 32KB` for I/O operations (defined in `main.rs`)

### Parallel Processing
- Uses `rayon` for parallel file processing
- Decompression of multiple files runs in parallel
- Some compression formats (gz, snappy) support parallel compression

### Memory Constraints
- Zip and 7z formats cannot stream when chained with other formats
- Must load entire archive in memory - warn users of potential RAM issues
- See `warn_user_about_loading_zip_in_memory()` in `commands/mod.rs`

### File Visibility
- `--hidden` flag: ignore hidden files (starting with `.`)
- `--gitignore` flag: respect `.gitignore` patterns
- Uses `ignore` crate for gitignore parsing

### Accessibility Mode
- Enabled via `--accessible` or `ACCESSIBLE` env var
- Reduces visual noise (progress bars, colors, etc.)
- Provides clear status messages for screen readers

## Common Pitfalls

1. **Don't use `unwrap()` in production code**: Use proper error handling
2. **Path handling**: Always use `EscapedPathDisplay` for user-facing output
3. **Cross-platform**: Remember Windows path separators and line endings
4. **Format ordering**: Archive formats (tar, zip, 7z) must come before compression
5. **Cleanup**: Delete incomplete files on error during compression
6. **Testing**: Run full test suite including snapshot tests before PR

## Dependencies of Note

- `clap` - CLI argument parsing with derive macros
- `tar` - Tar archive handling
- `zip` - Zip archive handling
- `sevenz-rust` - 7z support
- `flate2` - Gzip compression
- `xz2` - XZ/LZMA compression
- `bzip2-rs` - Bzip2 (pure Rust implementation)
- `zstd` - Zstandard compression
- `lz4_flex` - LZ4 compression
- `snap` - Snappy compression
- `unrar` - RAR decompression (optional)
- `rayon` - Parallel processing
- `fs-err` - Better filesystem errors
- `ignore` - Gitignore parsing
- `insta` - Snapshot testing

## Getting Help

- **Issues**: https://github.com/ouch-org/ouch/issues
- **Discussions**: https://github.com/ouch-org/ouch/discussions
- **Code of Conduct**: Follows Rust Official Code of Conduct
- **Contributing Guide**: See CONTRIBUTING.md

## Quick Reference for AI Assistants

### When Adding Code
- [ ] Follow rustfmt style (max width 120)
- [ ] Add proper error handling (no unwrap in production)
- [ ] Include relevant tests
- [ ] Update CLI args if adding flags/options
- [ ] Check cross-platform compatibility
- [ ] Add CHANGELOG entry

### When Fixing Bugs
- [ ] Reproduce the bug with a test
- [ ] Fix the issue
- [ ] Verify test now passes
- [ ] Check for similar issues elsewhere
- [ ] Update snapshots if output changed

### When Reviewing Code
- [ ] CI checks all pass
- [ ] Tests cover new functionality
- [ ] Error messages are helpful
- [ ] Documentation is updated
- [ ] No regressions in existing features
- [ ] Code follows project conventions

## Recent Development Activity

Latest commits focus on:
- WASI compilation support
- Dependency updates (clap, clap_complete, clap_mangen, parse-display, time, tempfile)
- Maintained by active dependency management (Dependabot)

---

*Last Updated: 2025-11-19*
*Ouch Version: 0.5.1*
