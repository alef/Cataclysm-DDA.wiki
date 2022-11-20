```mermaid
classDiagram
    base <|-- x64_windows_static
    x64_windows_static <|-- x64_release

    class base
    base : +String description="Base Build Configuration"
    base : +Path binaryDir="${sourceDir}/out/build/${presetName}"
    base : +Path installDir="${sourceDir}/out/install/${presetName}"

    class  x64_windows_static
    x64_windows_static : +String description="Link Statically"
    x64_windows_static : +Cache VCPKG_TARGET_TRIPLET="x64_windows_static"
    x64_windows_static : +Cache DYNAMIC_LINKING="False"

    class x64_release

```