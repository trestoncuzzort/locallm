# Security

Report a vulnerability privately on GitHub: open this repository's **Security** tab and choose **Report a
vulnerability** (https://github.com/trestoncuzzort/locallm/security/advisories/new). The report goes to the
maintainer and is not public. Please do not open a public issue for a vulnerability.

locallm has one maintainer and no older versions kept up to date: fixes land on `main`, so the supported version
is the newest commit on `main`.

What counts here: a download that `setup_training.py` uses although its bytes do not match the sha256 pinned in
that file; a checkpoint loader that runs code from a checkpoint file (the loaders read checkpoints with
`torch.load(..., weights_only=True)`); or the studio reading or writing outside the folders you picked.

One loader is the exception, by design: `continue_from_checkpoint.py --resume` reads its own `state.pt` with
`weights_only=False`, which runs any code a crafted file holds. Resume only from a run folder you made.

A number in a table that a script here does not reproduce is not a vulnerability, but it is a bug worth
reporting: a public issue is the place for it.
