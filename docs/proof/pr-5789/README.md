# PR #5789 — native Gemini-only proof

![Simplified Chinese Gemini-only Antigravity status item](gemini-zh-Hans.png)

Captured on December 23, 2026 from a freshly compiled, ad-hoc signed debug CodexBar app based on PR head `4757e733f5768b1e9437692b92c5390af5f474e8`, using a local synthetic proof adapter derived from the `verify/native-5789-xcode` workflow.

The visible native NSStatusItem uses the existing production renderer and stacked-provider composition: Antigravity above Codex, provider icons, regular size, tight spacing, monospaced digits, pipe separators and reset countdowns. Only Gemini's five-hour and weekly quotas are pinned for Antigravity: **5h 91% W 82%**, with no family prefixes. The Codex row (79% / 47%) and both countdowns are also synthetic. No account credentials or live provider data were used by the proof process.

Simplified Chinese was selected with `-AppleLanguages '(zh-Hans)' -appLanguage zh-Hans` and the same app-language TaskLocal override as the reference workflow. Packaged-resource lookup returned `设置…`; accessibility text included `Gemini 5 小时 91%` and `Gemini 每周 82%`.

Capture command: `screencapture -x -R1079,0,160,30 gemini-zh-Hans.png`. The button reported screen rectangle `1079,4,160,22`; the crop includes the menu-bar background. This is the original screenshot, without redrawn text or resizing.

Build environment: arm64 macOS 27.3 (26C62), Apple Swift 6.4.4, SwiftPM native backend and the installed macOS 26.5 SDK. This CLT-only host lacks Xcode's SwiftUI macro plugins: local compatibility edits expanded EnvironmentValues declarations into EnvironmentKey declarations, removed dependency preview blocks and omitted packaging the Xcode Widget extension. The production menu-bar renderer, status-item content code and zh-Hans strings were unchanged from the PR head. Build and packaged-app signature verification passed.

`make check` was attempted and stopped at the repository's Python containment prerequisite: installed Python 3.12.5 lacks `waitid` with `WNOWAIT`. Swift tests were not run.

Built executable SHA-256: `dc1d328803688f42fffd1d539a6114abac91acfc4fec32f07174a571dc73de46`.

This attachment demonstrates the Gemini-only configuration. The installed CodexBar was kept in place and its executable hash was unchanged. The evidence is hosted on a separate fork branch; no proof-only edits were added to the PR code branch.
