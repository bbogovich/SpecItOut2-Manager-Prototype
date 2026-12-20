**Requirement.** One library holds the logic of all five apps on all three platforms.

**Rationale.** HackCAD's core library with a C ABI, wrapped for Swift and used directly by Qt, shows the
pattern works: one implementation of derived status and anchoring, so the platforms never disagree (F-SUITE-6).

**Verification.** The shared conformance tests (A-CORE-7) on every platform.
