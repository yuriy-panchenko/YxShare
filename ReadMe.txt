# YxShare

YxShare is a small C++ utility library containing several independent components. It is best understood as a collection of reusable experiments and helpers, not as a complete market-data or trading application.

## Components

### Market-price pattern classification — `mwave::Pattern`

`MWave.h/.cpp` defines a compact representation of 32 five-point price-order patterns.

- `Pattern::FromPrices()` accepts five price values, ranks them from highest to lowest, and maps the relative ordering of the first three ranked points to one of the 32 entries in a lookup table.
- The table stores five-point orderings; `is_m()` and `is_w()` classify a pattern by comparing the final two entries.
- String conversion and accessors expose the pattern ID and table entry.

This is deterministic, rule-based encoding of relative price structure. It is not a predictive model, and the repository contains no backtesting, strategy evaluation, or trading execution. Inputs are assumed to be suitable finite prices: equal values and non-positive values are not given an explicit policy, and the ranking implementation can produce incorrect results for some such inputs.

### Swing/reversal detection — `mwave::SReversal`

`SReversal.h/.cpp` processes aligned open, high, and low price series and records candidate swing points and legs.

- Uses a configurable look-back period to identify candidate highs and lows.
- Maintains a small state machine that alternates between looking for highs and lows.
- Stores per-record leg, peak, highest, and lowest values in an output buffer.
- Supports stream serialization through the `ISerial` base class.

The algorithm works on price arrays supplied by the caller; this repository does not provide market-data acquisition, indicators, order execution, or a trading interface. The default reversal period is -1, so callers need to supply a meaningful positive period before using the detector. The caller must also size the output buffer with `Init()` before calling `Apply()`; the size and input-series consistency checks are assertions, not release-mode error handling.

### Tabular text reader — `csv::file`

`csv_file.h/.cpp` reads a file into column names and rows represented by string views into an internal buffer.

Notable implementation choices:

- Fields are separated by tab characters, so the parser is closer to a TSV reader than a general-purpose CSV parser.
- It has special handling for UTF-16 files with little-endian or big-endian byte-order marks, and a byte-widening fallback for input without those marks.
- When the first record contains non-numeric fields, it is treated as a header; otherwise generated column names are used.

It does not implement standard CSV quoting, escaped delimiters, or a general UTF-8 decoding pipeline. The parser's line construction also depends on finding line terminators, so a final record without a newline is not handled as a normal record. `Read()` currently returns `true` regardless of whether the file opened or parsing succeeded.

### Binary serialization — `ISerial`

`ISerial.h/.cpp` provides an abstract serialization interface and stream operators for derived objects. It also provides vector serialization by writing a 64-bit element count followed by the vector's raw in-memory bytes.

This is a compact native binary format, not a portable or self-describing interchange format. The vector implementation is only appropriate for trivially copyable element types and trusted, compatible input. It has no versioning, byte-order conversion, element-type restriction, or input-size limit. Stream operators catch and silently discard exceptions, making failures difficult for callers to detect.

There is also a concrete state-restoration defect in `SReversal::Serialize(std::istream&)`: the serialized last-leg value is read but then discarded, because `m_iLastLeg` is assigned the constant `1`. A save/load round trip therefore does not restore that part of the detector state correctly.

### Asynchronous task helper — `bee::hive`

`beehive.h` is a header-only helper built around `std::async` and `std::future`. It launches calls to a stored function, tracks outstanding futures, offers wait-for-any and wait-for-all operations, and limits the tracked task count using `std::thread::hardware_concurrency()`.

It is a small task-launching utility rather than a general-purpose thread pool: tasks are launched with `std::launch::async`, completion is polled, and there is no persistent worker queue. `wait_any()` polls futures in a tight loop. The implementation does not handle the permitted zero return from `hardware_concurrency()`; in the void-returning path, reaching `wait_any()` with no outstanding task can leave it polling forever. The wait-all path uses `wait()` rather than retrieving each result, so exceptions from asynchronous tasks can go unobserved. The header also uses standard-library facilities such as vector, mutex, thread, chrono, and unique_ptr without including all their defining headers directly, relying on transitive includes.

## Build

- Visual Studio solution: `YxShare.sln`
- Project: `YxShare.vcxproj`
- Visual C++ toolset: v143
- Configurations: Win32 and x64, Debug and Release
- The x64 configurations explicitly select C++20; the project does not declare a language standard for Win32.
- The project is configured as a static library. No external third-party library dependency is declared in the project file.

## Engineering notes and limitations

The source is useful as a compact example of several C++ techniques: templates, stream operators, state-machine processing, STL algorithms and containers, futures, and file parsing. It is not presented as production-ready software.

The repository contains no dedicated unit-test project, CI configuration, usage examples, or benchmark results. The algorithms' edge cases, serialization compatibility, parser behavior, and concurrency behavior are therefore not independently demonstrated here.

## Scope

YxShare demonstrates practical C++ utility development across data processing, serialization, stateful numerical logic, and asynchronous execution. Its strongest portfolio value is breadth: it shows work with the C++ standard library and several distinct problem types. The current repository does not establish production-level reliability, portable serialization, a standards-compliant CSV implementation, a robust thread-pool design, or a validated trading system.


## Additional source review

A closer review of the current implementation identifies a few further correctness and robustness concerns:

- `Pattern::FromPrices()` ranks values by repeatedly selecting the maximum and replacing the selected value with zero. This assumes the input prices are positive. If remaining values are negative, a previously selected zero can be selected again, producing an invalid ranking. Equal values are also resolved by first occurrence rather than by an explicitly documented tie policy.
- `SReversal::Apply()` relies on the caller having called `Init()` with a buffer large enough for the supplied series. The size relationship is enforced only by assertions, which are normally disabled in Release builds.
- The CSV/TSV parser stores field views into its internal buffer. Those views are valid only while that buffer remains unchanged; callers should not retain them across another read or buffer-changing operation.
- The serialization format writes native in-memory representations. In addition to portability and versioning concerns, deserialization currently trusts the stored vector length before resizing, so untrusted or corrupt input can request an excessive allocation.

These observations reinforce that the components are useful prototypes and utilities, but need defensive input validation and tests before being used with untrusted files or production data.
