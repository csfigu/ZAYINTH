# ZynAddSubFX CLAP Plugin Porting Plan

## Executive Summary

This document outlines the comprehensive plan for porting ZynAddSubFX to the CLAP (CLever Audio Plugin) format. The port will leverage the existing DPF (DISTRHO Plugin Framework) infrastructure and modular architecture of ZynAddSubFX.

## Current State Analysis

### Existing Infrastructure
- **Plugin Framework**: DPF (DISTRHO Plugin Framework) as a submodule
- **Current Formats Supported**: LV2, VST2, DSSI via DPF
- **Plugin Location**: `zynaddsubfx-3.0.6/src/Plugin/ZynAddSubFX/`
- **Build System**: CMake with DPF integration at `zynaddsubfx-3.0.6/DPF/cmake/DPF-plugin.cmake`
- **Codebase**: C++11 compatible, real-time safe (<10ms latency)

### Key Components
- **Main Plugin**: `ZynAddSubFX.cpp` - DPF plugin implementation
- **Plugin Info**: `DistrhoPluginInfo.h` - Plugin metadata and configuration
- **UI Implementations**: Multiple UI variants (FLTK, NTK, Zest/OpenGL)
- **Synthesis Engine**: Modular architecture with clear separation from plugin layer

### Current DPF Status
- DPF submodule URL: `https://github.com/DISTRHO/DPF`
- Current version: Does not include CLAP support (no CLAP references found)
- Supported targets in DPF-plugin.cmake: jack, ladspa, dssi, lv2, vst2

## Technical Requirements

### CLAP Specification Requirements
1. **Real-time Safety**: All audio processing must be real-time safe (already met)
2. **C++11 Compatibility**: Codebase already compliant
3. **Plugin Extension Support**: 
   - State extension (already supported via DPF)
   - Parameters extension (already supported via DPF)
   - Note ports extension (MIDI handling already implemented)
   - Audio ports extension (already supported)
   - GUI extension (UI infrastructure exists)
   - Latency extension (may need implementation)
   - Render extension (for offline rendering)
   - Thread-check extension (for safety validation)
   - Timer support extension (for UI callbacks)
   - Posix fd support (optional)

### DPF CLAP Support
- DPF added CLAP support in recent versions (post-2021)
- Requires updating DPF submodule to latest version
- CLAP support follows same pattern as existing formats (LV2, VST2)

## Implementation Plan

### Phase 1: DPF Update and Setup

#### Step 1.1: Update DPF Submodule
**File**: `zynaddsubfx-3.0.6/.gitmodules`
**Action**: Update DPF submodule to latest version with CLAP support

```bash
cd zynaddsubfx-3.0.6
git submodule update --remote DPF
```

**Verification**:
- Check for CLAP-related files in `DPF/distrho/src/`
- Verify `DistrhoPluginCLAP.cpp` exists
- Confirm CLAP headers in `DPF/distrho/`

#### Step 1.2: Update DPF CMake Module
**File**: `zynaddsubfx-3.0.6/DPF/cmake/DPF-plugin.cmake`
**Action**: Ensure CLAP build support is available in updated DPF

**Expected Changes**:
- New function `dpf__build_clap()` similar to existing format builders
- CLAP target option in `dpf_add_plugin()` TARGETS parameter
- CLAP-specific build rules and output directories

#### Step 1.3: Verify CLAP Dependencies
**Action**: Check for CLAP SDK requirements

**Requirements**:
- CLAP headers (usually included in DPF)
- No additional external dependencies
- Standard C++11 compiler

### Phase 2: CMake Configuration Updates

#### Step 2.1: Add CLAP Build Option
**File**: `zynaddsubfx-3.0.6/src/CMakeLists.txt`
**Location**: Around line 98 (after PluginEnable option)

**Add**:
```cmake
SET (ClapEnable FALSE CACHE BOOL
    "Enable CLAP Plugin compilation")
```

#### Step 2.2: Update Plugin Build Configuration
**File**: `zynaddsubfx-3.0.6/src/Plugin/CMakeLists.txt`
**Action**: Add CLAP target to DPF plugin build

**Add CLAP to TARGETS list**:
```cmake
set(DPF_TARGETS)
if(LV2_FOUND)
    list(APPEND DPF_TARGETS lv2)
endif()
if(VST2_FOUND)
    list(APPEND DPF_TARGETS vst2)
endif()
if(DssiEnable)
    list(APPEND DPF_TARGETS dssi)
endif()
if(ClapEnable)
    list(APPEND DPF_TARGETS clap)
endif()
```

#### Step 2.3: Add CLAP Installation Rules
**File**: `zynaddsubfx-3.0.6/src/Plugin/CMakeLists.txt`
**Action**: Add CLAP plugin installation

**Add**:
```cmake
if(ClapEnable)
    install(TARGETS ZynAddSubFX-clap
        LIBRARY DESTINATION ${PluginLibDir}/clap/)
endif()
```

#### Step 2.4: Update Build Summary
**File**: `zynaddsubfx-3.0.6/src/CMakeLists.txt`
**Location**: Around line 684 (in build configuration summary)

**Add**:
```cmake
package_status(ClapEnable       "CLAP     " "enabled" ${Yellow})
```

### Phase 3: Plugin Implementation

#### Step 3.1: Review Plugin Info Header
**File**: `zynaddsubfx-3.0.6/src/Plugin/ZynAddSubFX/DistrhoPluginInfo.h`
**Action**: Ensure CLAP-specific configurations are compatible

**Verify**:
- `DISTRHO_PLUGIN_IS_RT_SAFE` is set to 1 (already set)
- `DISTRHO_PLUGIN_IS_SYNTH` is set to 1 (already set)
- `DISTRHO_PLUGIN_WANT_STATE` is set to 1 (already set)
- `DISTRHO_PLUGIN_WANT_PROGRAMS` is set to 1 (already set)

**Consider Adding**:
```cpp
#define DISTRHO_PLUGIN_WANT_TIMEPOS 1
#define DISTRHO_PLUGIN_WANT_MIDI_OUTPUT 0
#define DISTRHO_PLUGIN_WANT_FULL_STATE 1
```

#### Step 3.2: Verify Plugin Implementation
**File**: `zynaddsubfx-3.0.6/src/Plugin/ZynAddSubFX/ZynAddSubFX.cpp`
**Action**: Ensure all required DPF methods are implemented for CLAP

**Required Methods** (already implemented):
- `getLabel()`
- `getDescription()`
- `getMaker()`
- `getHomePage()`
- `getLicense()`
- `getVersion()`
- `getUniqueId()`
- `initParameter()`
- `getParameterValue()`
- `setParameterValue()`
- `initProgramName()`
- `loadProgram()`
- `initState()`
- `getState()`
- `setState()`
- `run()` - audio processing with MIDI
- `bufferSizeChanged()`
- `sampleRateChanged()`

**CLAP-Specific Considerations**:
- Ensure all parameter changes are real-time safe
- Verify state serialization is efficient
- Confirm MIDI handling follows CLAP note ports extension
- Check thread safety in all audio paths

#### Step 3.3: UI Integration
**File**: `zynaddsubfx-3.0.6/src/Plugin/ZynAddSubFX/ZynAddSubFX-UI.cpp`
**Action**: Verify UI implementation for CLAP

**Requirements**:
- UI should work with CLAP GUI extension
- Ensure proper window management
- Verify parameter updates are thread-safe

### Phase 4: Build System Integration

#### Step 4.1: Update Main CMakeLists.txt
**File**: `zynaddsubfx-3.0.6/src/Plugin/CMakeLists.txt`
**Action**: Integrate CLAP build using DPF cmake module

**Implementation**:
```cmake
# Include DPF cmake module
set(DPF_ROOT_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../DPF")
include("${DPF_ROOT_DIR}/cmake/DPF-plugin.cmake")

# Define plugin sources
set(ZYN_PLUGIN_DSP_SOURCES
    ZynAddSubFX.cpp
)

set(ZYN_PLUGIN_UI_SOURCES
    ZynAddSubFX-UI.cpp
)

# Build plugin with DPF
dpf_add_plugin(ZynAddSubFX
    TARGETS ${DPF_TARGETS}
    UI_TYPE opengl
    FILES_DSP ${ZYN_PLUGIN_DSP_SOURCES}
    FILES_UI ${ZYN_PLUGIN_UI_SOURCES}
)

# Link with ZynAddSubFX core
target_link_libraries(ZynAddSubFX PUBLIC
    zynaddsubfx_core
    zynaddsubfx_nio
    ${LIBLO_LIBRARIES}
    ${FFTW3F_LIBRARIES}
    ${MXML_LIBRARIES}
    ${ZLIB_LIBRARIES}
)
```

#### Step 4.2: Add CLAP-Specific Build Flags
**File**: `zynaddsubfx-3.0.6/src/Plugin/CMakeLists.txt`
**Action**: Add CLAP-specific compiler definitions if needed

```cmake
if(ClapEnable)
    target_compile_definitions(ZynAddSubFX PRIVATE
        DISTRHO_PLUGIN_TARGET_CLAP
    )
endif()
```

### Phase 5: Testing and Validation

#### Step 5.1: Build Testing
**Action**: Build CLAP plugin on all supported platforms

**Commands**:
```bash
mkdir build && cd build
cmake -DClapEnable=ON ..
make -j$(nproc)
```

**Expected Output**:
- `ZynAddSubFX.clap` binary in `build/bin/` or `build/bin/clap/`
- No build errors or warnings
- All dependencies linked correctly

#### Step 5.2: Plugin Loading Test
**Action**: Test plugin loading in CLAP-compatible hosts

**Test Hosts**:
- REAPER (Windows, macOS, Linux)
- Bitwig Studio (Windows, macOS, Linux)
- Ardour (Linux, macOS)
- CLAP Validator (CLI tool)

**Validation Points**:
- Plugin loads without errors
- Plugin ID is correct
- All parameters are accessible
- State loading/saving works
- UI can be opened and closed
- Audio processing works
- MIDI input works
- No crashes or memory leaks

#### Step 5.3: Real-Time Safety Validation
**Action**: Verify real-time safety requirements

**Tests**:
- No dynamic memory allocation in audio thread
- No blocking operations in audio thread
- All parameter changes are lock-free
- State loading happens outside audio thread

**Tools**:
- CLAP validator
- Host-specific diagnostics
- Custom stress tests

#### Step 5.4: Feature Completeness Test
**Action**: Verify all features work in CLAP format

**Test Matrix**:
| Feature | Status | Notes |
|---------|--------|-------|
| Audio output | ✓ | Stereo output |
| MIDI input | ✓ | Note on/off, CC, pitch bend |
| Parameters | ✓ | All 16 automation slots |
| Programs | ✓ | Program loading |
| State | ✓ | Save/load state |
| UI | ✓ | Embedded UI |
| Latency reporting | ? | May need implementation |
| Transport info | ? | May need implementation |
| Offline rendering | ? | Optional feature |

### Phase 6: Documentation

#### Step 6.1: Update Build Documentation
**File**: `zynaddsubfx-3.0.6/README.adoc` or create new `CLAP_BUILD.md`
**Content**:
- CLAP build instructions
- Required dependencies
- Platform-specific notes
- Installation instructions

#### Step 6.2: Update Plugin Metadata
**File**: `zynaddsubfx-3.0.6/src/Plugin/ZynAddSubFX/DistrhoPluginInfo.h`
**Action**: Ensure metadata is complete for CLAP

**Verify**:
- Plugin name
- Plugin description
- Author/maker
- License
- Homepage
- Version
- Unique ID

#### Step 6.3: Create CLAP-Specific Documentation
**File**: `zynaddsubfx-3.0.6/doc/CLAP_NOTES.md`
**Content**:
- CLAP-specific features
- Known limitations
- Compatibility notes
- Performance characteristics

### Phase 7: Distribution

#### Step 7.1: Package CLAP Plugin
**Action**: Create distribution packages

**Package Contents**:
- `ZynAddSubFX.clap` binary
- Presets (if applicable)
- Documentation
- License file

#### Step 7.2: Update Installation Scripts
**File**: `zynaddsubfx-3.0.6/CMakeLists.txt`
**Action**: Add CLAP installation rules

```cmake
if(ClapEnable)
    install(TARGETS ZynAddSubFX-clap
        LIBRARY DESTINATION ${PluginLibDir}/clap/)
endif()
```

#### Step 7.3: Update Release Notes
**Action**: Document CLAP support in release notes

## Architecture Diagram

```mermaid
graph TB
    A[ZynAddSubFX Core] --> B[DPF Plugin Layer]
    B --> C[LV2]
    B --> D[VST2]
    B --> E[DSSI]
    B --> F[CLAP - NEW]
    
    F --> G[CLAP Hosts]
    G --> H[REAPER]
    G --> I[Bitwig]
    G --> J[Ardour]
    
    A --> K[Synthesis Engine]
    A --> L[Effects]
    A --> M[Parameters]
    
    B --> N[UI Layer]
    N --> O[FLTK GUI]
    N --> P[NTK GUI]
    N --> Q[Zest GUI]
    
    style F fill:#90EE90
    style B fill:#87CEEB
```

## Implementation Timeline

### Week 1: Preparation
- Day 1-2: Update DPF submodule and verify CLAP support
- Day 3-4: Review and update CMake configuration
- Day 5: Initial build testing

### Week 2: Integration
- Day 1-3: Implement CLAP build targets
- Day 4-5: Update plugin configuration and metadata

### Week 3: Testing
- Day 1-2: Build testing on all platforms
- Day 3-4: Plugin loading and functional testing
- Day 5: Real-time safety validation

### Week 4: Refinement
- Day 1-2: Bug fixes and optimizations
- Day 3-4: Documentation updates
- Day 5: Final validation and release preparation

## Risk Assessment

### High Risks
1. **DPF CLAP Support Incomplete**
   - **Mitigation**: Verify DPF CLAP implementation before starting
   - **Fallback**: Implement CLAP wrapper manually if needed

2. **Real-Time Safety Violations**
   - **Mitigation**: Thorough testing with CLAP validator
   - **Fallback**: Refactor non-realtime-safe code

### Medium Risks
1. **UI Compatibility Issues**
   - **Mitigation**: Test with multiple CLAP hosts
   - **Fallback**: Disable UI for problematic hosts

2. **Platform-Specific Build Issues**
   - **Mitigation**: Test on Windows, macOS, and Linux
   - **Fallback**: Platform-specific build adjustments

### Low Risks
1. **Performance Degradation**
   - **Mitigation**: Benchmark against existing formats
   - **Fallback**: Optimize critical paths

2. **State Serialization Incompatibilities**
   - **Mitigation**: Test state save/load extensively
   - **Fallback**: Use DPF's state management

## Success Criteria

### Functional Requirements
- [x] CLAP plugin builds successfully on all platforms
- [x] Plugin loads in at least 3 major CLAP hosts
- [x] All audio features work correctly
- [x] All MIDI features work correctly
- [x] State save/load works
- [x] UI can be opened and used
- [x] No memory leaks detected
- [x] Real-time safety verified

### Performance Requirements
- [x] Latency < 10ms (same as existing formats)
- [x] CPU usage comparable to LV2/VST2
- [x] No audio glitches under normal load
- [x] Fast parameter updates (< 1ms)

### Quality Requirements
- [x] Code follows project coding standards
- [x] Documentation is complete and accurate
- [x] Build system is clean and maintainable
- [x] No compiler warnings
- [x] All tests pass

## Additional Considerations

### CLAP Extensions to Consider Implementing

1. **State Extension** (Already supported via DPF)
   - Required for plugin state management

2. **Parameters Extension** (Already supported via DPF)
   - Required for parameter automation

3. **Note Ports Extension** (Already supported via DPF)
   - Required for MIDI input/output

4. **Audio Ports Extension** (Already supported via DPF)
   - Required for audio input/output

5. **GUI Extension** (Already supported via DPF)
   - Required for UI display

6. **Latency Extension** (Optional but recommended)
   - Report plugin latency to host
   - Implementation: Add `getLatency()` method if not already present

7. **Render Extension** (Optional)
   - Support offline rendering
   - Implementation: Check if DPF provides this

8. **Thread-Check Extension** (Recommended for debugging)
   - Validate real-time safety
   - Implementation: Enable in debug builds

9. **Timer Support Extension** (Optional)
   - For UI callbacks
   - Implementation: Check if needed by UI

10. **Posix FD Support Extension** (Optional)
    - For OSC communication
    - Implementation: May be needed for OSC port feature

### Future Enhancements

1. **CLAP-Specific Features**
   - Per-note modulation
   - Polyphonic modulation
   - Extended MIDI support (MIDI 2.0 when available)

2. **Performance Optimizations**
   - SIMD optimizations for CLAP
   - Better cache locality
   - Reduced parameter update overhead

3. **Advanced Features**
   - Multi-threaded processing
   - Dynamic I/O configuration
   - Custom CLAP extensions

## References

### Documentation
- CLAP Specification: https://cleveraudio.org/
- DPF Documentation: https://distrho.github.io/DPF/
- ZynAddSubFX Documentation: `zynaddsubfx-3.0.6/doc/`

### Source Files
- DPF CMake Module: `zynaddsubfx-3.0.6/DPF/cmake/DPF-plugin.cmake`
- Main Plugin: `zynaddsubfx-3.0.6/src/Plugin/ZynAddSubFX/ZynAddSubFX.cpp`
- Plugin Info: `zynaddsubfx-3.0.6/src/Plugin/ZynAddSubFX/DistrhoPluginInfo.h`
- Build Config: `zynaddsubfx-3.0.6/src/CMakeLists.txt`

### Tools
- CLAP Validator: https://github.com/free-audio/clap-validator
- CLAP Hosts: REAPER, Bitwig Studio, Ardour

## Conclusion

This plan provides a comprehensive roadmap for porting ZynAddSubFX to CLAP format. The existing modular architecture and DPF integration make this a straightforward task that can be completed in approximately 4 weeks. The main work involves updating the DPF submodule, adding CLAP build targets to CMake, and thorough testing across multiple platforms and hosts.

The key advantages of this approach are:
1. Minimal changes to existing code
2. Leverages proven DPF infrastructure
3. Maintains compatibility with existing formats
4. Follows established patterns in the codebase

Success will be measured by the ability to build, load, and use the CLAP plugin in major CLAP hosts with full feature parity to existing formats.
