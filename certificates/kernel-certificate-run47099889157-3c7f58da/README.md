# Official CI kernel certificate: run 47099889157 on commit 3c7f58da

`kernel-certificate-run47099889157.zip` is the GitHub Actions artifact `kernel-certificate`
(artifact id 15715781733) from the push run of the workflow "Kernel certificate":

- Run: https://github.com/BenFrohman/StandardConjectures/actions/runs/47099889157 (conclusion: success)
- Commit: 3c7f58da0ae3723a09414637a1e35f5924911e54 (main, "Merge pull request #7 from BenFrohman/ga50-ci-layout")
- Run date: 2026-12-03 05:51 CT (11:51 UTC)
- Artifact expires on GitHub: 2027-03-03
- Zip SHA-256: b33690e2d54f77058c2d531a706870f62a40ce60904781994edfe23baff955aa

The zip is committed byte-for-byte as GitHub produced it (downloaded from the artifact API; its
members were checked against `gh run download` of the same artifact). The Lean sources, lakefile,
lake-manifest.json and lean-toolchain at 3c7f58da are identical to those on `main` when this file was added.

Contents (8 files, unmodified; SHA-256 of each in `SHA256SUMS.txt`):
KernelCertificateAudit.lean, axioms.raw.txt, axioms.txt, build.log, environment.txt, leanchecker.txt, modules.txt, sorry-scan.txt.

Result lines, quoted from the files:
- environment.txt: `lean-toolchain: leanprover/lean4:v4.26.0`
- build.log: `Build completed successfully (3 jobs).`
- sorry-scan.txt: `RESULT: 0 hits`
- axioms.txt: `AUDIT PASS: 2 theorems in 1 modules depend only on propext, Classical.choice, Quot.sound (or on no axioms)`
- leanchecker.txt: `RESULT: 1 of 1 modules replayed through the kernel, 0 failures`

Why a zip and not the extracted files: the artifact's generated `KernelCertificateAudit.lean`
has no module header and is not a built module, so committing it extracted would put an
unbuilt `.lean` file in the tree. The zip keeps every artifact file exactly as CI produced it.

The older certificate files elsewhere in certificates/ (run 43955645232) are unchanged and kept as history.
